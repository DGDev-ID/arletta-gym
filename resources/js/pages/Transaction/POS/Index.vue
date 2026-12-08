<script setup lang="ts">
import { Head, router, useForm } from '@inertiajs/vue3';
import { ref, computed, onMounted, watch } from 'vue';
import { Notyf } from 'notyf';
import 'notyf/notyf.min.css';
import AppLayout from '@/layouts/AppLayout.vue';
import Heading from '@/components/Heading.vue';
import Input from '@/components/ui/input/Input.vue';
import Pagination from '@/components/Pagination.vue';
import { Trash2, Search } from 'lucide-vue-next';
import { type BreadcrumbItem } from '@/types';
import { formatRupiah } from '@/helpers/formatRupiah';

const props = defineProps<{
    gyms: { id: number; name: string }[];
    products: any;
    pendingTransactions: any[];
    successTransactions: any; // paginated object dari Laravel
    selectedGymId: number | null;
    isSuperAdmin: boolean;
    filters: { product_search: string | null };
}>();

const breadcrumbItems: BreadcrumbItem[] = [
    { title: 'Kasir Pembayaran', href: '/transaction/pos' },
];

const selectedGym = ref(props.selectedGymId ?? (props.gyms && props.gyms[0] ? props.gyms[0].id : null));

const productSearch = ref(props.filters?.product_search ?? '');

let searchTimeout: ReturnType<typeof setTimeout> | null = null;
watch(productSearch, (val) => {
    if (searchTimeout) clearTimeout(searchTimeout);
    searchTimeout = setTimeout(() => {
        router.get('/transaction/pos', {
            gym_id: selectedGym.value,
            product_search: val || undefined,
        }, { preserveState: true, preserveScroll: true });
    }, 400);
});

const cart = ref<Record<number, number>>({});
const productCache = ref<Record<number, any>>({});

const form = useForm({ items: [], payment_method: '', cash_paid: null as number | null, created_by: '' as string });

// Nama kasir — persisted di localStorage
const kasirName = ref('');
onMounted(() => {
    kasirName.value = localStorage.getItem('pos_kasir_name') ?? '';
});
const saveKasirName = () => {
    localStorage.setItem('pos_kasir_name', kasirName.value);
};

const cashInput = ref<number | null>(null);

const cashChange = computed(() => {
    if (cashInput.value === null || cashInput.value < cartTotal.value) return null;
    return cashInput.value - cartTotal.value;
});

const notyf = new Notyf({
    duration: 3000,
    position: { x: 'right', y: 'bottom' },
    ripple: true,
    dismissible: true,
});

const products = computed(() => props.products?.data || []);

watch(
    products,
    (list) => {
        for (const p of list) {
            productCache.value[p.id] = p;
        }
    },
    { immediate: true },
);

const cartItems = computed(() => {
    return Object.entries(cart.value).map(([productId, qty]) => {
        const id = Number(productId);
        const product = products.value.find((p: any) => p.id === id) ?? productCache.value[id];
        return { product, quantity: qty };
    }).filter(i => i.product);
});

const cartTotal = computed(() => cartItems.value.reduce((sum, it) => sum + (it.product.sell_price * it.quantity), 0));

const changeGym = () => {
    productSearch.value = '';
    router.get('/transaction/pos', { gym_id: selectedGym.value }, { preserveState: true });
    cart.value = {};
    productCache.value = {};
};

const inc = (product: any) => {
    productCache.value[product.id] = product;
    const currentQty = cart.value[product.id] || 0;
    if (currentQty >= product.stock) {
        notyf.error(`Stok ${product.name} hanya tersedia ${product.stock} unit.`);
        return;
    }
    cart.value[product.id] = currentQty + 1;
};

const dec = (product: any) => {
    if (!cart.value[product.id]) return;
    cart.value[product.id] = cart.value[product.id] - 1;
    if (cart.value[product.id] <= 0) delete cart.value[product.id];
};

const openCheckout = ref(false);

const generatePayment = (method: string) => {
    // Validasi stok sebelum checkout
    const outOfStock = cartItems.value.filter(i => i.quantity > (i.product.stock ?? 0));
    if (outOfStock.length > 0) {
        outOfStock.forEach(i => {
            notyf.error(`Stok ${i.product.name} tidak mencukupi! Tersedia: ${i.product.stock ?? 0}, diminta: ${i.quantity}.`);
        });
        return;
    }

    if (method === 'cash') {
        if (cashInput.value === null || cashInput.value === 0) {
            notyf.error('Masukkan nominal uang yang dibayarkan terlebih dahulu.');
            return;
        }
        if (cashInput.value < cartTotal.value) {
            notyf.error(`Uang yang dibayar (${formatRupiah(cashInput.value)}) kurang dari total (${formatRupiah(cartTotal.value)}).`);
            return;
        }
        form.cash_paid = cashInput.value;
    } else {
        form.cash_paid = null; // debit tidak perlu cash_paid
    }

    form.payment_method = method;
    form.items = cartItems.value.map(i => ({ product_id: i.product.id, quantity: i.quantity }));
    form.created_by = kasirName.value || '';
    form.post('/transaction/pos', {
        onSuccess: () => {
            cashInput.value = null;
            openCheckout.value = false;
        },
    });
};

const makeSuccess = (id: number) => {
    if (!confirm('Tandai transaksi ini berhasil dan kurangi stok?')) return;
    router.post(`/transaction/pos/${id}/make-success`);
};

const makeFailed = (id: number) => {
    if (!confirm('Tandai transaksi ini gagal dan hapus log?')) return;
    router.post(`/transaction/pos/${id}/make-failed`);
};

const successList = computed(() => (props.successTransactions?.data ?? []).map((t: any, idx: number) => ({
    no: (props.successTransactions.current_page - 1) * props.successTransactions.per_page + idx + 1,
    id: t.id,
    items: t.products?.map((p: any) => `${p.product?.name ?? '-'} x${p.quantity}`).join(', ') || '-',
    totalPrice: t.total_price || 0,
    cashPaid: t.cash_paid,
    cashChange: t.cash_change,
    kasirName: t.created_by || '-',
    date: t.created_at,
    paymentMethod: t.payment_method || '-',
    rawProducts: t.products ?? [],
    gymName: t.products?.[0]?.product?.gym?.name ?? 'Arletta Gym',
    gymAddress: t.products?.[0]?.product?.gym?.address ?? '-',
})));

const exportCsv = () => {
    window.location.href = '/transaction/pos/export-csv';
};

const printInvoice = async (trx: any) => {
    const totalPrice = Math.round(Number(trx.totalPrice));
    const fee = 0;
    const payload = {
        gym: {
            name: trx.gymName,
            address: trx.gymAddress,
        },
        created_by: trx.kasirName ?? '-',
        payment_method: trx.paymentMethod.charAt(0).toUpperCase() + trx.paymentMethod.slice(1).toLowerCase(),
        total_price: totalPrice,
        fee,
        cash_paid: trx.cashPaid ?? 0,
        cash_change: trx.cashChange ?? 0,
        total_pay: totalPrice + fee,
        item_details: trx.rawProducts.map((p: any) => ({
            item_name: p.product?.name ?? '-',
            item_price: Math.round(Number(p.sell_price) / Math.max(Number(p.quantity), 1)),
            item_quantity: Number(p.quantity),
            subtotal: Math.round(Number(p.sell_price)),
        })),
    };
    try {
        await fetch('http://localhost:5000/print', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
        });
        notyf.success('Print berhasil dikirim ke printer.');
    } catch {
        notyf.error('Gagal mengirim ke printer. Pastikan print server aktif di localhost:5000.');
    }
};

const downloadInvoice = (id: number) => {
    window.open(`/transaction/pos/${id}/invoice-pdf`, '_blank');
};

const deletingPosId = ref<number | null>(null);
function deleteSuccessTransaction(id: number) {
    if (!confirm('Yakin ingin menghapus transaksi ini? Data tidak bisa dikembalikan.')) return;
    deletingPosId.value = id;
    router.delete(`/transaction/pos/${id}`, {
        preserveScroll: true,
        onSuccess: () => notyf.success('Transaksi berhasil dihapus.'),
        onError: () => notyf.error('Gagal menghapus transaksi.'),
        onFinish: () => { deletingPosId.value = null; },
    });
}
</script>

<template>
    <AppLayout :breadcrumbs="breadcrumbItems">
        <Head title="Kasir Pembayaran" />

        <div class="min-h-screen bg-muted/40 py-10">
            <div class="max-w-7xl mx-auto px-6 space-y-8">

                <div class="flex items-center justify-between">
                    <Heading variant="small" title="Kasir Pembayaran" description="Menu Pembayaran Produk" />
                </div>

                <div class="grid md:grid-cols-3 gap-6">

                    <div class="md:col-span-2 space-y-4">
                        <div class="flex flex-col items-start gap-4">
                            <div class="flex items-center gap-2">
                                <label class="text-sm font-medium whitespace-nowrap">Pilih Gym</label>
                                <select v-model="selectedGym" @change="changeGym"
                                    class="h-10 rounded-md border border-input bg-background px-3 py-2 text-sm">
                                    <option v-for="g in props.gyms" :key="g.id" :value="g.id">{{ g.name }}</option>
                                </select>
                            </div>
                            <div class="flex flex-wrap items-center justify-between w-full gap-4">
                                <div class="flex items-center gap-2">
                                <label class="text-sm font-medium whitespace-nowrap">Nama Kasir</label>
                                <input
                                    v-model="kasirName"
                                    @blur="saveKasirName"
                                    @keyup.enter="saveKasirName"
                                    type="text"
                                    placeholder="Masukkan nama kasir..."
                                    class="h-10 rounded-md border border-input bg-background px-3 py-2 text-sm w-44 focus:outline-none focus:ring-2 focus:ring-primary/50"
                                />
                                <span v-if="kasirName" class="text-xs text-emerald-600 font-medium">✓ Tersimpan</span>
                            </div>
                            <!-- Search Produk -->
                        <div class="relative w-full sm:w-64 ml-auto">
                            <span class="absolute left-3 top-1/2 -translate-y-1/2 text-muted-foreground pointer-events-none">
                                <Search :size="16" />
                            </span>
                            <input
                                v-model="productSearch"
                                type="text"
                                placeholder="Cari nama produk..."
                                class="w-full h-10 pl-9 pr-4 rounded-xl border border-input bg-background text-sm focus:outline-none focus:ring-2 focus:ring-primary/40"
                            />
                        </div>
                        </div>
                        </div>
                        <div class="rounded-2xl border bg-background shadow-sm overflow-hidden">
                            <div class="overflow-x-auto w-full">
                            <table class="min-w-full text-sm">
                                <thead class="bg-muted/50">
                                    <tr class="text-muted-foreground">
                                        <th class="px-6 py-4 text-left font-medium">Nama</th>
                                        <th class="px-6 py-4 text-left font-medium">Kategori</th>
                                        <th class="px-6 py-4 text-right font-medium">Harga</th>
                                        <th class="px-6 py-4 text-right font-medium">Stok</th>
                                        <th class="px-6 py-4 text-right font-medium">Aksi</th>
                                    </tr>
                                </thead>

                                <tbody>
                                    <tr v-for="prod in products" :key="prod.id" class="border-t hover:bg-muted/40 transition">
                                        <td class="px-6 py-4 font-medium">{{ prod.name }}</td>
                                        <td class="px-6 py-4 text-muted-foreground">{{ prod.category?.name || '-' }}</td>
                                        <td class="px-6 py-4 text-right">{{ formatRupiah(prod.sell_price) }}</td>
                                        <td class="px-6 py-4 text-right">{{ prod.stock }}</td>
                                        <td class="px-6 py-4 text-right">
                                            <div class="flex justify-end items-center gap-3">
                                                <button @click="dec(prod)" type="button"
                                                    class="inline-flex items-center justify-center w-8 h-8 rounded-md bg-red-100 text-red-600 hover:bg-red-600 hover:text-white transition"
                                                    title="Kurangi">
                                                    -
                                                </button>

                                                <div class="w-8 text-center font-medium">{{ cart[prod.id] || 0 }}</div>

                                                <button @click="inc(prod)" type="button"
                                                    :disabled="(cart[prod.id] || 0) >= prod.stock"
                                                    :class="[
                                                        'inline-flex items-center justify-center w-8 h-8 rounded-md transition',
                                                        (cart[prod.id] || 0) >= prod.stock
                                                            ? 'bg-muted text-muted-foreground cursor-not-allowed opacity-50'
                                                            : 'bg-green-100 text-green-700 hover:bg-green-700 hover:text-white'
                                                    ]"
                                                    :title="(cart[prod.id] || 0) >= prod.stock ? 'Stok habis' : 'Tambah'">
                                                    +
                                                </button>
                                            </div>
                                        </td>
                                    </tr>

                                    <tr v-if="products.length === 0">
                                        <td colspan="5" class="px-6 py-10 text-center text-muted-foreground">Tidak ada produk.</td>
                                    </tr>
                                </tbody>
                            </table>
                            </div>
                            <div class="p-4" v-if="props.products?.links">
                                <Pagination :links="props.products.links" preserveState />
                            </div>
                        </div>

                        <div class="rounded-2xl border bg-background shadow-sm overflow-hidden">
                            <div class="p-6 border-b">
                                <h3 class="font-semibold">Pending Transactions</h3>
                            </div>

                            <div class="overflow-x-auto w-full">
                            <table class="min-w-full text-sm">
                                <thead class="bg-muted/50">
                                    <tr class="text-muted-foreground">
                                        <th class="px-6 py-4 text-left font-medium">Tanggal</th>
                                        <th class="px-6 py-4 text-left font-medium">Items</th>
                                        <th class="px-6 py-4 text-right font-medium">Total</th>
                                        <th class="px-6 py-4 text-right font-medium">Aksi</th>
                                    </tr>
                                </thead>

                                <tbody>
                                    <tr v-for="trx in props.pendingTransactions" :key="trx.id" class="border-t hover:bg-muted/40 transition">
                                        <td class="px-6 py-4">{{ new Date(trx.created_at).toLocaleString('id-ID', { year: 'numeric', month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit' }) }}</td>
                                        <td class="px-6 py-4">
                                            <ul class="text-sm">
                                                <li v-for="p in trx.products" :key="p.id">{{ p.product?.name }} x {{ p.quantity }}</li>
                                            </ul>
                                        </td>
                                        <td class="px-6 py-4 text-right">{{ formatRupiah(trx.total_price) }}</td>
                                        <td class="px-6 py-4 text-right">
                                            <div class="flex justify-end items-center gap-2">
                                                <button @click="makeSuccess(trx.id)" class="inline-flex items-center justify-center rounded-xl bg-green-50 px-3 py-1.5 text-sm font-medium text-green-700 hover:bg-green-600 hover:text-white transition">Make Success</button>
                                                <button @click="makeFailed(trx.id)" class="inline-flex items-center justify-center rounded-xl bg-red-50 px-3 py-1.5 text-sm font-medium text-red-700 hover:bg-red-600 hover:text-white transition">Make Failed</button>
                                            </div>
                                        </td>
                                    </tr>

                                    <tr v-if="props.pendingTransactions.length === 0">
                                        <td colspan="4" class="px-6 py-10 text-center text-muted-foreground">Tidak ada transaksi pending.</td>
                                    </tr>
                                </tbody>
                            </table>
                            </div>
                        </div>

                    </div>

                    
                    <div class="space-y-4">
                        <div class="rounded-2xl border bg-background shadow-sm p-4 w-80">
                            <h3 class="font-semibold">Keranjang</h3>
                            <div v-if="cartItems.length > 0" class="space-y-2 mt-3">
                                <div v-for="it in cartItems" :key="it.product.id" class="flex justify-between">
                                    <div>
                                        <div class="font-medium">{{ it.product.name }}</div>
                                        <div class="text-xs text-muted-foreground">{{ it.quantity }} x {{ formatRupiah(it.product.sell_price) }}</div>
                                    </div>
                                    <div class="font-medium">{{ formatRupiah(it.product.sell_price * it.quantity) }}</div>
                                </div>

                                <hr />
                                <div class="flex justify-between font-semibold mt-2">Total <div>{{ formatRupiah(cartTotal) }}</div></div>

                                <div class="mt-4 flex gap-2">
                                    <button @click="openCheckout = true" class="flex-1 inline-flex items-center justify-center rounded-xl bg-primary px-5 py-2.5 text-sm font-medium text-primary-foreground shadow-sm hover:opacity-90">Checkout</button>
                                    <button @click="cart = {}" class="inline-flex items-center justify-center rounded-xl border px-5 py-2.5 text-sm">Clear</button>
                                </div>
                            </div>
                            <div v-else class="text-sm text-muted-foreground mt-3">Keranjang kosong</div>
                        </div>

                        <div v-if="openCheckout" class="fixed right-8 top-24 w-96 rounded-2xl border bg-background shadow-lg p-6">
                            <h3 class="font-semibold">Checkout</h3>
                            <div class="mt-3 space-y-2">
                                <div v-for="it in cartItems" :key="it.product.id" class="flex justify-between">
                                    <div>{{ it.product.name }} x {{ it.quantity }}</div>
                                    <div>{{ formatRupiah(it.product.sell_price * it.quantity) }}</div>
                                </div>
                                <hr />
                                <div class="flex justify-between font-semibold">Total <div>{{ formatRupiah(cartTotal) }}</div></div>

                                <div class="mt-4 space-y-4">
                                    <p class="text-sm font-medium text-muted-foreground">Pilih Metode Pembayaran</p>

                                    <!-- Input Cash -->
                                    <div class="rounded-xl border bg-emerald-50/50 p-3 space-y-3">
                                        <p class="text-xs font-semibold text-emerald-700 uppercase tracking-wide">Pembayaran Cash</p>
                                        <div class="space-y-1">
                                            <label class="text-xs text-muted-foreground">Nominal Uang Dibayarkan</label>
                                            <Input
                                                v-model.number="cashInput"
                                                type="number"
                                                min="0"
                                                placeholder="Masukkan nominal..."
                                                class="h-9 text-sm"
                                            />
                                        </div>
                                        <!-- Kembalian preview -->
                                        <div v-if="cashInput !== null && cashInput > 0" class="flex justify-between items-center rounded-lg bg-white border px-3 py-2">
                                            <span class="text-xs text-muted-foreground">Kembalian</span>
                                            <span
                                                :class="cashChange !== null && cashChange >= 0 ? 'text-emerald-600 font-bold' : 'text-red-500 font-bold'"
                                                class="text-sm"
                                            >
                                                {{ cashChange !== null ? formatRupiah(cashChange) : 'Uang kurang!' }}
                                            </span>
                                        </div>
                                        <button @click="generatePayment('cash')" :disabled="form.processing"
                                            class="w-full inline-flex items-center justify-center gap-1.5 rounded-xl bg-emerald-600 px-5 py-2.5 text-sm font-medium text-white shadow-sm hover:bg-emerald-700 disabled:opacity-60 transition">
                                            Bayar Cash
                                        </button>
                                    </div>

                                    <!-- Debit -->
                                    <button @click="generatePayment('debit')" :disabled="form.processing"
                                        class="w-full inline-flex items-center justify-center gap-1.5 rounded-xl bg-blue-600 px-5 py-2.5 text-sm font-medium text-white shadow-sm hover:bg-blue-700 disabled:opacity-60 transition">
                                        Bayar Debit
                                    </button>

                                    <button @click="openCheckout = false" class="w-full inline-flex items-center justify-center rounded-xl border px-5 py-2.5 text-sm">Tutup</button>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="md:col-span-3 rounded-4xl border bg-background shadow-sm overflow-hidden">
                            <div class="p-4 flex justify-between items-center">
                                <h3 class="font-medium mb-2">Success Transactions</h3>
                                <button @click="exportCsv"
                                    class="inline-flex items-center justify-center rounded-xl bg-primary px-4 py-2 text-sm font-medium text-primary-foreground shadow-sm hover:opacity-90">
                                    Export CSV
                                </button>
                            </div>
                            <div class="overflow-x-auto w-full">
                            <table class="min-w-full text-sm">
                                <thead class="bg-muted/50">
                                    <tr class="text-muted-foreground">
                                        <th class="px-6 py-3 text-left">No</th>
                                        <th class="px-6 py-3 text-left">Items</th>
                                        <th class="px-6 py-3 text-left">Total Harga</th>
                                        <th class="px-6 py-3 text-left">Metode</th>
                                        <th class="px-6 py-3 text-right">Dibayar</th>
                                        <th class="px-6 py-3 text-right">Kembalian</th>
                                        <th class="px-6 py-3 text-left">Kasir</th>
                                        <th class="px-6 py-3 text-left">Tanggal</th>
                                        <th class="px-6 py-3 text-center">Aksi</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr v-for="trx in successList" :key="trx.id" class="border-t hover:bg-muted/40 transition">
                                        <td class="px-6 py-3">{{ trx.no }}</td>
                                        <td class="px-6 py-3 font-medium">{{ trx.items }}</td>
                                        <td class="px-6 py-3 font-semibold">{{ formatRupiah(trx.totalPrice) }}</td>
                                        <td class="px-6 py-3 text-center">
                                            <span
                                                :class="trx.paymentMethod === 'cash' ? 'bg-emerald-100 text-emerald-700' : trx.paymentMethod === 'debit' ? 'bg-blue-100 text-blue-700' : 'bg-muted text-muted-foreground'"
                                                class="inline-flex items-center rounded-full px-2.5 py-0.5 text-xs font-semibold capitalize"
                                            >{{ trx.paymentMethod }}</span>
                                        </td>
                                        <td class="px-6 py-3 text-right">
                                            <span v-if="trx.paymentMethod === 'cash' && trx.cashPaid !== null" class="font-medium">
                                                {{ formatRupiah(trx.cashPaid) }}
                                            </span>
                                            <span v-else class="text-muted-foreground text-xs">-</span>
                                        </td>
                                        <td class="px-6 py-3 text-right">
                                            <span v-if="trx.paymentMethod === 'cash' && trx.cashChange !== null"
                                                :class="Number(trx.cashChange) > 0 ? 'text-emerald-600 font-semibold' : 'text-muted-foreground'">
                                                {{ formatRupiah(trx.cashChange) }}
                                            </span>
                                            <span v-else class="text-muted-foreground text-xs">-</span>
                                        </td>
                                        <td class="px-6 py-3">
                                            <span class="text-sm font-medium">{{ trx.kasirName }}</span>
                                        </td>                                        
                                        <td class="px-6 py-3">
                                            {{ new Date(trx.date).toLocaleString('id-ID', { year: 'numeric', month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit' }) }}
                                        </td>
                                        <td class="px-6 py-3">
                                            <div class="flex items-center gap-2">
                                                <button
                                                    @click="printInvoice(trx)"
                                                    type="button"
                                                    class="inline-flex items-center gap-1 rounded-lg bg-amber-50 px-3 py-1.5 text-xs font-semibold text-amber-700 hover:bg-amber-500 hover:text-white transition"
                                                    title="Kirim ke printer"
                                                >
                                                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                                                        <path stroke-linecap="round" stroke-linejoin="round" d="M6.72 13.829c-.24.03-.48.062-.72.096m.72-.096a42.415 42.415 0 0110.56 0m-10.56 0L6.34 18m10.94-4.171c.24.03.48.062.72.096m-.72-.096L17.66 18m0 0l.229 2.523a1.125 1.125 0 01-1.12 1.227H7.231c-.662 0-1.18-.568-1.12-1.227L6.34 18m11.318 0h1.091A2.25 2.25 0 0021 15.75V9.456c0-1.081-.768-2.015-1.837-2.175a48.055 48.055 0 00-1.913-.247M6.34 18H5.25A2.25 2.25 0 013 15.75V9.456c0-1.081.768-2.015 1.837-2.175a48.041 48.041 0 011.913-.247m10.5 0a48.536 48.536 0 00-10.5 0m10.5 0V3.375c0-.621-.504-1.125-1.125-1.125h-8.25c-.621 0-1.125.504-1.125 1.125v3.659M18 10.5h.008v.008H18V10.5zm-3 0h.008v.008H15V10.5z" />
                                                    </svg>
                                                </button>

                                                <button
                                                    @click="downloadInvoice(trx.id)"
                                                    type="button"
                                                    class="inline-flex items-center gap-1 rounded-lg bg-indigo-50 px-3 py-1.5 text-xs font-semibold text-indigo-700 hover:bg-indigo-600 hover:text-white transition"
                                                    title="Download Invoice PDF"
                                                >
                                                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                                                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5M16.5 12L12 16.5m0 0L7.5 12m4.5 4.5V3" />
                                                    </svg>
                                                </button>

                                                <!-- Tombol hapus hanya untuk Super Admin -->
                                                <button
                                                    v-if="props.isSuperAdmin"
                                                    @click="deleteSuccessTransaction(trx.id)"
                                                    :disabled="deletingPosId === trx.id"
                                                    class="inline-flex items-center justify-center w-7 h-7 rounded-lg bg-rose-50 hover:bg-rose-500 text-rose-600 hover:text-white transition disabled:opacity-50"
                                                    title="Hapus Transaksi"
                                                >
                                                    <Trash2 :size="13" />
                                                </button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr v-if="successList.length === 0">
                                        <td colspan="9" class="px-6 py-10 text-center text-muted-foreground">Tidak ada transaksi sukses.</td>
                                    </tr>
                                </tbody>
                            </table>
                            </div>
                            <!-- Pagination -->
                            <div class="mt-4 mb-6 px-4">
                                <Pagination :links="props.successTransactions.links" preserveState preserveScroll />
                            </div>
                        </div>
                </div>
            </div>
        </div>
    </AppLayout>
</template>
