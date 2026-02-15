<script setup>
import { Head, Link } from '@inertiajs/vue3';

defineProps({
    canLogin: {
        type: Boolean,
        default: false,
    },
    canRegister: {
        type: Boolean,
        default: false,
    },
});

const features = [
    {
        title: 'Pohon Keluarga Terstruktur',
        description: 'Visualisasi relasi keluarga inti hingga generasi besar dalam satu tampilan rapi.',
    },
    {
        title: 'Data Anggota Terpusat',
        description: 'Simpan biodata, pasangan, dan keturunan secara konsisten serta mudah dicari.',
    },
    {
        title: 'Akses Bertahap',
        description: 'Mulai dari data dasar dulu, lalu kembangkan silsilah secara bertahap sesuai kebutuhan.',
    },
];
</script>

<template>
    <Head title="Silsilah Keluarga" />

    <div class="min-h-screen bg-stone-100 text-stone-800">
        <div class="mx-auto flex min-h-screen w-full max-w-5xl flex-col px-6 py-8 sm:px-10 lg:px-12">
            <header class="flex items-center justify-between">
                <div class="inline-flex items-center gap-3">
                    <div class="grid h-9 w-9 place-items-center rounded-full bg-emerald-700 text-sm font-semibold text-white">
                        SK
                    </div>
                    <div>
                        <p class="text-sm font-semibold tracking-wide text-stone-900">Silsilah Keluarga</p>
                        <p class="text-xs text-stone-500">Aplikasi Web Genealogi</p>
                    </div>
                </div>

                <nav v-if="canLogin" class="flex items-center gap-2">
                    <Link
                        v-if="$page.props.auth.user"
                        :href="route('dashboard')"
                        class="rounded-md border border-stone-300 px-3 py-1.5 text-sm font-medium text-stone-700 transition hover:border-stone-400 hover:text-stone-900"
                    >
                        Dashboard
                    </Link>

                    <template v-else>
                        <Link
                            :href="route('login')"
                            class="rounded-md border border-stone-300 px-3 py-1.5 text-sm font-medium text-stone-700 transition hover:border-stone-400 hover:text-stone-900"
                        >
                            Masuk
                        </Link>
                        <Link
                            v-if="canRegister"
                            :href="route('register')"
                            class="rounded-md bg-emerald-700 px-3 py-1.5 text-sm font-medium text-white transition hover:bg-emerald-800"
                        >
                            Daftar
                        </Link>
                    </template>
                </nav>
            </header>

            <main class="my-auto py-10">
                <section class="rounded-2xl border border-stone-200 bg-white p-6 shadow-sm sm:p-8">
                    <p class="text-xs font-semibold uppercase tracking-[0.2em] text-emerald-700">Landing Page</p>
                    <h1 class="mt-3 max-w-2xl text-3xl font-semibold leading-tight text-stone-900 sm:text-4xl">
                        Kelola silsilah keluarga dalam tampilan yang ringkas dan mudah dipahami.
                    </h1>
                    <p class="mt-4 max-w-2xl text-sm leading-relaxed text-stone-600 sm:text-base">
                        Catat hubungan antar anggota keluarga, susun generasi, dan jaga riwayat keluarga tetap terdokumentasi dengan baik.
                    </p>

                    <div class="mt-6 flex flex-wrap items-center gap-3" v-if="canLogin && !$page.props.auth.user">
                        <Link
                            :href="route('register')"
                            v-if="canRegister"
                            class="rounded-md bg-emerald-700 px-4 py-2 text-sm font-medium text-white transition hover:bg-emerald-800"
                        >
                            Mulai Sekarang
                        </Link>
                        <Link
                            :href="route('login')"
                            class="rounded-md border border-stone-300 px-4 py-2 text-sm font-medium text-stone-700 transition hover:border-stone-400 hover:text-stone-900"
                        >
                            Sudah Punya Akun
                        </Link>
                    </div>
                </section>

                <section class="mt-5 grid gap-3 sm:grid-cols-3">
                    <Link
                        :href="route('family-tree.sample')"
                        class="rounded-xl border border-emerald-200 bg-white p-4 shadow-sm transition hover:border-emerald-400 hover:shadow"
                    >
                        <div class="inline-flex rounded-full bg-emerald-100 px-2 py-0.5 text-[11px] font-semibold text-emerald-700">
                            Klik untuk lihat contoh
                        </div>
                        <h2 class="mt-2 text-sm font-semibold text-stone-900">{{ features[0].title }}</h2>
                        <p class="mt-2 text-sm leading-relaxed text-stone-600">{{ features[0].description }}</p>
                    </Link>

                    <article
                        v-for="feature in features.slice(1)"
                        :key="feature.title"
                        class="rounded-xl border border-stone-200 bg-white p-4 shadow-sm"
                    >
                        <h2 class="text-sm font-semibold text-stone-900">{{ feature.title }}</h2>
                        <p class="mt-2 text-sm leading-relaxed text-stone-600">{{ feature.description }}</p>
                    </article>
                </section>
            </main>

            <footer class="pt-2 text-xs text-stone-500">
                Dibangun dengan Laravel, Vue, Inertia, Tailwind, dan Vite.
            </footer>
        </div>
    </div>
</template>
