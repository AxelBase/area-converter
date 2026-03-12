<script lang="ts">
    import { base } from '$app/paths';
    import { fade, fly } from 'svelte/transition';

    const posts = [
        {
            href: '/blog/posts/post1',
            icon: 'bi-bullseye',
            title: 'Why High Precision Matters',
            description: 'Explore how 12 decimal places ensure accurate results for scientific and land applications far beyond standard converters.'
        },
        {
            href: '/blog/posts/post2',
            icon: 'bi-cpu',
            title: 'The Conversion Engine',
            description: 'A look at how we use exact conversion factors relative to square meters to deliver repeatable calculations across 24+ units.'
        },
        {
            href: '/blog/posts/post3',
            icon: 'bi-globe',
            title: 'Global Unit Range',
            description: 'From metric and imperial to regional measures like bigha and feddan—diverse land measurement systems in one interface.'
        },
        {
            href: '/blog/posts/post4',
            icon: 'bi-calculator',
            title: 'Adaptive Formatting',
            description: 'Discover the logic behind showing more decimals for tiny factors while keeping everyday values clean and readable.'
        },
        {
            href: '/blog/posts/post5',
            icon: 'bi-arrow-left-right',
            title: 'The Power of the Swap',
            description: 'Learn how the swap button preserves your input value while instantly recalculating in the opposite direction.'
        },
        {
            href: '/blog/posts/post6',
            icon: 'bi-shield-check',
            title: 'Privacy & Speed',
            description: 'All calculations happen in your browser. Zero data leaves your device, ensuring instant performance and privacy.'
        },
        {
            href: '/blog/posts/post7',
            icon: 'bi-house-gear',
            title: 'Real-World Scenarios',
            description: 'Practical examples of how this tool helps in real estate, agriculture, DIY projects, and professional education.'
        }
    ];
</script>

<svelte:head>
    <title>Blog | Area Converter Insights</title>
    <meta name="description" content="In-depth articles on high-precision area conversions and practical land measurement." />
</svelte:head>

<div class="container py-5 blog-wrapper" in:fade={{ duration: 600 }}>
    <header class="blog-header text-center mb-5" in:fly={{ y: -20, duration: 800 }}>
        <span class="badge rounded-pill mb-3 px-3 py-2 text-uppercase fw-bold">Articles & Guides</span>
        <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-lilac)">
            Converter Insights
        </h1>
        <p class="lead text-muted mx-auto" style="max-width: 700px;">
            Deep dives into conversion mechanics, precision math, and global land measurement systems.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post, i}
            <div in:fly={{ y: 20, duration: 500, delay: i * 100 }}>
                <a href="{base}{post.href}" class="card post-card h-100 shadow-sm border-0 text-decoration-none">
                    <div class="card-body p-4 d-flex flex-column">
                        <div class="icon-box mb-3">
                            <i class="bi {post.icon}"></i>
                        </div>
                        <h2 class="post-title h5 fw-bold mb-3">{post.title}</h2>
                        <p class="post-description text-muted flex-grow-1 mb-4">
                            {post.description}
                        </p>
                        <div class="read-more-wrapper mt-auto">
                            <span class="read-more fw-bold">
                                Read Article <i class="bi bi-arrow-right ms-1"></i>
                            </span>
                        </div>
                    </div>
                </a>
            </div>
        {/each}
    </div>
</div>

<style>
    .blog-wrapper {
        padding-top: 3rem;
        padding-bottom: 6rem;
    }

    .badge {
        background-color: var(--brand-lilac-light);
        color: var(--brand-lilac);
        letter-spacing: 1px;
        font-size: 0.75rem;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
        gap: 2rem;
    }

    .post-card {
        border-radius: 20px;
        background: #ffffff;
        transition: all 0.3s cubic-bezier(0.165, 0.84, 0.44, 1);
        position: relative;
        overflow: hidden;
    }

    .post-card::before {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 4px;
        background: var(--brand-lilac);
        opacity: 0;
        transition: opacity 0.3s ease;
    }

    .post-card:hover {
        transform: translateY(-8px);
        box-shadow: 0 20px 40px rgba(109, 63, 91, 0.12) !important;
    }

    .post-card:hover::before {
        opacity: 1;
    }

    .icon-box {
        width: 48px;
        height: 48px;
        background: #f8f6f7;
        border-radius: 12px;
        display: flex;
        align-items: center;
        justify-content: center;
        color: var(--brand-lilac);
        font-size: 1.5rem;
        transition: all 0.3s ease;
    }

    .post-card:hover .icon-box {
        background: var(--brand-lilac);
        color: white;
    }

    .post-title {
        color: #2d3436;
        transition: color 0.3s ease;
    }

    .post-card:hover .post-title {
        color: var(--brand-lilac);
    }

    .post-description {
        font-size: 0.95rem;
        line-height: 1.6;
    }

    .read-more {
        color: var(--brand-lilac);
        font-size: 0.9rem;
        display: flex;
        align-items: center;
        transition: gap 0.3s ease;
    }

    .post-card:hover .read-more i {
        transform: translateX(5px);
        transition: transform 0.3s ease;
    }

    @media (max-width: 768px) {
        .display-4 {
            font-size: 2.5rem;
        }
    }
</style>