<script setup>
import { Head, Link } from '@inertiajs/vue3';

const grandParents = {
    husband: 'H. Ahmad Pratama',
    wife: 'Hj. Siti Rahmawati',
};

const secondGenerationFamilies = [
    {
        husband: 'Budi Pratama',
        wife: 'Maya Lestari',
        children: ['Fajar Budi', 'Nadia Budi'],
    },
    {
        husband: 'Rina Pratama',
        wife: 'Andi Saputra',
        children: ['Raka Andi'],
    },
    {
        husband: 'Dewi Pratama',
        wife: 'Yusuf Mahendra',
        children: ['Luna Yusuf', 'Gilang Yusuf'],
    },
];
</script>

<template>
    <Head title="Contoh Pohon Keluarga" />

    <div class="min-h-screen bg-stone-100 text-stone-800">
        <div class="mx-auto w-full max-w-5xl px-6 py-8 sm:px-10 lg:px-12">
            <header class="flex flex-wrap items-center justify-between gap-3">
                <div>
                    <p class="text-xs font-semibold uppercase tracking-[0.2em] text-emerald-700">Contoh Data</p>
                    <h1 class="mt-2 text-2xl font-semibold text-stone-900 sm:text-3xl">Pohon Keluarga 3 Generasi</h1>
                    <p class="mt-2 text-sm text-stone-600">Simulasi sederhana struktur keluarga dari kakek-nenek sampai cucu.</p>
                </div>
                <Link
                    :href="route('home')"
                    class="rounded-md border border-stone-300 px-3 py-1.5 text-sm font-medium text-stone-700 transition hover:border-stone-400 hover:text-stone-900"
                >
                    Kembali
                </Link>
            </header>

            <main class="mt-6 rounded-2xl border border-stone-200 bg-white p-5 shadow-sm sm:p-8">
                <section>
                    <div class="mb-3 flex items-center gap-3">
                        <span class="inline-flex rounded-full bg-emerald-100 px-3 py-1 text-xs font-semibold text-emerald-700">Generasi 1</span>
                        <div class="h-px flex-1 bg-stone-200"></div>
                    </div>
                    <div class="mx-auto max-w-md rounded-xl border border-stone-200 bg-stone-50 p-4">
                        <div class="grid gap-2 sm:grid-cols-[1fr_auto_1fr] sm:items-center">
                            <div class="rounded-md bg-white px-3 py-2 text-center text-sm font-medium text-stone-800">{{ grandParents.husband }}</div>
                            <span class="text-center text-xs font-semibold uppercase tracking-wide text-emerald-700">Menikah</span>
                            <div class="rounded-md bg-white px-3 py-2 text-center text-sm font-medium text-stone-800">{{ grandParents.wife }}</div>
                        </div>
                    </div>
                </section>

                <div class="mx-auto h-8 w-px bg-emerald-300"></div>

                <section>
                    <div class="mb-3 flex items-center gap-3">
                        <span class="inline-flex rounded-full bg-emerald-100 px-3 py-1 text-xs font-semibold text-emerald-700">Generasi 2</span>
                        <div class="h-px flex-1 bg-stone-200"></div>
                    </div>

                    <div class="hidden lg:block">
                        <div class="mx-auto mb-4 h-px w-10/12 bg-emerald-300"></div>
                    </div>

                    <div class="grid gap-4 lg:grid-cols-3">
                        <article
                            v-for="family in secondGenerationFamilies"
                            :key="`${family.husband}-${family.wife}`"
                            class="rounded-xl border border-stone-200 bg-stone-50 p-4"
                        >
                            <div class="grid gap-2 sm:grid-cols-[1fr_auto_1fr] sm:items-center">
                                <div class="rounded-md bg-white px-3 py-2 text-center text-sm font-medium text-stone-800">{{ family.husband }}</div>
                                <span class="text-center text-[11px] font-semibold uppercase tracking-wide text-emerald-700">Menikah</span>
                                <div class="rounded-md bg-white px-3 py-2 text-center text-sm font-medium text-stone-800">{{ family.wife }}</div>
                            </div>

                            <div class="mx-auto my-3 h-6 w-px bg-emerald-300"></div>

                            <div class="rounded-lg border border-dashed border-emerald-300 bg-white p-3">
                                <p class="mb-2 text-[11px] font-semibold uppercase tracking-wide text-emerald-700">Anak</p>
                                <div class="grid gap-2">
                                    <div
                                        v-for="child in family.children"
                                        :key="child"
                                        class="rounded-md border border-stone-200 bg-stone-50 px-3 py-2 text-sm font-medium text-stone-700"
                                    >
                                        {{ child }}
                                    </div>
                                </div>
                            </div>
                        </article>
                    </div>
                </section>
            </main>
        </div>
    </div>
</template>
