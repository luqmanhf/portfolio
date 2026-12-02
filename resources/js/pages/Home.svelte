<script lang="ts">
    import { Link, page } from '@inertiajs/svelte';
    import ArrowUpRight from '@lucide/svelte/icons/arrow-up-right';
    import ArrowDown from '@lucide/svelte/icons/arrow-down';
    import Moon from '@lucide/svelte/icons/moon';
    import Sun from '@lucide/svelte/icons/sun';
    import AppHead from '@/components/AppHead.svelte';
    import { themeState } from '@/lib/theme.svelte';

    const auth = $derived(page.props.auth);
    const { appearance, updateAppearance } = themeState();

    function toggleTheme() {
        const nextTheme = appearance.value === 'dark' ? 'light' : 'dark';
        updateAppearance(nextTheme);
    }

    const profile = {
        name: 'Luqman Hakim Firdaus',
        headline: 'Full Stack Developer | Cloud Engineer | UI/UX',
        available: true,
        bio: 'Im adapt',
        email: 'wahyu@example.com',
        github: 'https://github.com/luqmanhf',
        linkedin: 'https://www.linkedin.com/in/luqman-hakim-firdaus-247447281/',
    };

    const projects = [
        {
            title: 'Politeknik Semen Indonesia',
            tagline: 'Profile Website & CMS Admin Website',
            description:
                'Platform deployment open-source untuk deploy aplikasi secara mandiri (self-hosted) dengan manajemen kontainer otomatis, SSL gratis, dan build logs real-time.',
            tags: ['Laravel', 'React', 'Docker', 'Tailwind CSS', 'Filament'],
            demo: 'https://example.com',
            github: 'https://github.com/WahyuS002/uploy',
        },
    ];

    const experiences = [
        {
            role: 'Full Stack Engineer',
            company: 'Tech Startup / Company',
            period: '2023 — Present',
            location: 'Remote',
            description:
                'Merancang dan membangun arsitektur frontend serta backend berskala produksi. Mengoptimalkan performa halaman dan mengimplementasikan arsitektur modular berbasis komponen modern.',
            tech: ['Svelte 5', 'Laravel', 'TypeScript', 'Tailwind CSS'],
        },
        {
            role: 'Frontend Developer',
            company: 'Digital Solutions',
            period: '2021 — 2023',
            location: 'Hybrid',
            description:
                'Mengembangkan UI/UX responsif untuk berbagai produk SaaS klien. Berkolaborasi dengan tim backend dalam integrasi API dan state management.',
            tech: ['Vue.js', 'JavaScript', 'Tailwind CSS', 'REST API'],
        },
    ];

    const skillCategories = [
        {
            title: 'Frontend',
            skills: [
                'Svelte 5 / SvelteKit',
                'TypeScript',
                'Tailwind CSS v4',
                'Vue.js',
                'HTML5 / Modern CSS',
            ],
        },
        {
            title: 'Backend',
            skills: [
                'Laravel / PHP',
                'Go (Golang)',
                'Node.js',
                'RESTful APIs',
                'WebSockets',
            ],
        },
        {
            title: 'Database & DevOps',
            skills: [
                'PostgreSQL',
                'MySQL / SQLite',
                'Docker',
                'Git / GitHub',
                'Linux / CI/CD',
            ],
        },
    ];
</script>

<AppHead title="{profile.name} - Portofolio">
    <link rel="preconnect" href="https://rsms.me/" />
    <link rel="stylesheet" href="https://rsms.me/inter/inter.css" />
</AppHead>

<!-- Container Luar Website (dengan Garis Pembatas Sisi) -->
<div class="flex min-h-screen w-full flex-col items-center bg-background text-foreground antialiased selection:bg-neutral-200 selection:text-neutral-900 dark:selection:bg-neutral-800 dark:selection:text-neutral-100">
    <!-- Main Framed Container: max-w-3xl dengan border-x border-border -->
    <div class="flex min-h-screen w-full max-w-3xl flex-col justify-between border-x border-border bg-background px-6 py-8 sm:px-12 sm:py-12">
        <!-- Content Wrapper -->
        <div class="flex flex-col gap-12 sm:gap-14">
            <!-- Navigation & Header Bar -->
            <header class="flex items-center justify-between border-b border-border pb-6">
                <a
                    href="/"
                    class="group flex items-center gap-2 text-sm font-semibold tracking-tight transition-colors hover:text-neutral-600 dark:hover:text-neutral-300"
                >
                    <span class="flex h-7 w-7 items-center justify-center rounded-md bg-neutral-900 text-xs font-bold text-neutral-100 dark:bg-neutral-100 dark:text-neutral-900">
                        {profile.name.charAt(0)}
                    </span>
                    <span>{profile.name}</span>
                </a>

                <nav class="flex items-center gap-3 sm:gap-4">
                    <button
                        onclick={toggleTheme}
                        aria-label="Toggle theme"
                        class="flex h-8 w-8 items-center justify-center rounded-md border border-border text-muted-foreground transition-colors hover:bg-muted hover:text-foreground"
                    >
                        {#if appearance.value === 'dark'}
                            <Sun class="h-4 w-4" />
                        {:else}
                            <Moon class="h-4 w-4" />
                        {/if}
                    </button>
                </nav>
            </header>

            <section class="flex flex-col gap-5">
                <div class="flex flex-col gap-2">
                    <h1 class="text-3xl font-bold tracking-tight sm:text-4xl lg:text-5xl">
                        I write, plan, build
                    </h1>
                    <p class="text-base font-medium text-muted-foreground sm:text-lg">
                        {profile.headline}
                    </p>
                </div>

                <p class="max-w-2xl text-sm leading-relaxed text-muted-foreground -mt-4 sm:text-base">
                    {profile.bio}
                </p>

                <!-- Social & Action Links -->
                <div class="mt-2 flex flex-wrap items-center gap-3">
                   

                    {#if profile.github}
                        <a
                            href={profile.github}
                            target="_blank"
                            rel="noreferrer"
                            class="inline-flex items-center gap-2 rounded-lg border border-border bg-card px-3.5 py-2 text-xs font-medium text-foreground transition-colors hover:bg-muted sm:text-sm"
                        >
                            <svg class="h-4 w-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"></path>
                            </svg>
                            GitHub
                            
                        </a>
                    {/if}

                    {#if profile.linkedin}
                        <a
                            href={profile.linkedin}
                            target="_blank"
                            rel="noreferrer"
                            class="inline-flex items-center gap-2 rounded-lg border border-border bg-card px-3.5 py-2 text-xs font-medium text-foreground transition-colors hover:bg-muted sm:text-sm"
                        >
                            <svg class="h-4 w-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                <path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/>
                            </svg>
                            LinkedIn
                            
                        </a>
                    {/if}
                </div>
            </section>

            <!-- Featured Projects Section -->
            <section id="projects" class="flex flex-col gap-6 pt-4">
                <div class="flex items-center justify-between border-b border-border pb-3">
                    <div class="flex items-center gap-2">
                        <h2 class="text-xl font-bold tracking-tight sm:text-2xl">
                            Featured Projects
                        </h2>
                    </div>
                    <span class="text-xs text-muted-foreground font-mono">
                        {projects.length} Works
                    </span>
                </div>

                <div class="grid grid-cols-1 gap-4">
                    {#each projects as project}
                        <article class="group relative flex flex-col justify-between rounded-xl border border-border bg-card p-5 transition-all hover:border-neutral-400 hover:shadow-xs dark:hover:border-neutral-700">
                            <div class="flex flex-col gap-3">
                                <div class="flex items-center justify-between gap-2">
                                    <h3 class="text-base font-semibold text-foreground sm:text-lg">
                                        {project.title}
                                    </h3>
                                   
                                    
                                </div>

                                <p class="text-xs font-medium text-neutral-500 dark:text-neutral-400">
                                    {project.tagline}
                                </p>

                                <p class="text-xs leading-relaxed text-muted-foreground sm:text-sm">
                                    {project.description}
                                </p>
                            </div>

                            <div class="mt-4 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between border-t border-border/60 pt-4">
                                <!-- Tech Stack Tags -->
                                <div class="flex flex-wrap gap-1.5">
                                    {#each project.tags as tag}
                                        <span class="rounded-md bg-muted px-2 py-0.5 text-[11px] text-muted-foreground">
                                            {tag}
                                        </span>
                                    {/each}
                                </div>

                                <!-- Action Links -->
                                <div class="flex items-center gap-3">
                                    {#if project.github}
                                        <a
                                            href={project.github}
                                            target="_blank"
                                            rel="noreferrer"
                                            class="inline-flex items-center gap-1 text-xs font-medium text-muted-foreground transition-colors hover:text-foreground"
                                        >
                                            Open
                                            <ArrowDown class="h-3 w-3" />
                                        </a>
                                    {/if}
                                    {#if project.demo}
                                        <a
                                            href={project.demo}
                                            target="_blank"
                                            rel="noreferrer"
                                            class="inline-flex items-center gap-1 text-xs font-medium text-foreground underline-offset-4 hover:underline"
                                        >
                                            Source
                                            <ArrowUpRight class="h-3 w-3" />
                                        </a>
                                    {/if}
                                </div>
                            </div>
                        </article>
                    {/each}
                </div>
            </section>

            <!-- Work Experience Section -->
            <section id="experience" class="flex flex-col gap-6 pt-4">
                <div class="flex items-center gap-2 border-b border-border pb-3">
                    <h2 class="text-xl font-bold tracking-tight sm:text-2xl">
                        Work Experience
                    </h2>
                </div>

                <div class="flex flex-col gap-6">
                    {#each experiences as exp}
                        <div class="relative flex flex-col gap-2 rounded-xl border border-border bg-card p-5">
                            <div class="flex flex-col justify-between gap-1 sm:flex-row sm:items-center">
                                <div>
                                    <h3 class="text-base font-semibold text-foreground">
                                        {exp.role}
                                    </h3>
                                    <p class="text-xs font-medium text-muted-foreground sm:text-sm">
                                        {exp.company} • {exp.location}
                                    </p>
                                </div>
                                <span class="text-xs font-mono text-muted-foreground">
                                    {exp.period}
                                </span>
                            </div>

                            <p class="mt-2 text-xs leading-relaxed text-muted-foreground sm:text-sm">
                                {exp.description}
                            </p>

                            <div class="mt-2 flex flex-wrap gap-1.5 pt-2">
                                {#each exp.tech as t}
                                    <span class="rounded-md bg-muted px-2 py-0.5 text-[11px] text-muted-foreground">
                                        {t}
                                    </span>
                                {/each}
                            </div>
                        </div>
                    {/each}
                </div>
            </section>

            <!-- Skills & Tech Stack Section -->
            <section id="skills" class="flex flex-col gap-6 pt-4">
                <div class="flex items-center gap-2 border-b border-border pb-3">
                    <h2 class="text-xl font-bold tracking-tight sm:text-2xl">
                        Skills & Technologies
                    </h2>
                </div>

                <div class="grid grid-cols-1 gap-4 sm:grid-cols-3">
                    {#each skillCategories as cat}
                        <div class="flex flex-col gap-3 rounded-xl border border-border bg-card p-4">
                            <h3 class="text-xs font-semibold uppercase tracking-wider text-muted-foreground">
                                {cat.title}
                            </h3>
                            <ul class="flex flex-col gap-2">
                                {#each cat.skills as skill}
                                    <li class="flex items-center gap-2 text-xs font-medium text-foreground sm:text-sm">
                                        <span class="h-1.5 w-1.5 rounded-full bg-neutral-400 dark:bg-neutral-600"></span>
                                        {skill}
                                    </li>
                                {/each}
                            </ul>
                        </div>
                    {/each}
                </div>
            </section>
        </div>

        <footer class="mt-16 flex flex-col items-center justify-between gap-4 border-t border-border pt-8 text-center sm:flex-row sm:text-left">
            <p class="text-xs text-muted-foreground">
                © {new Date().getFullYear()} {profile.name}. All rights reserved.
            </p>
        </footer>
    </div>
</div>
