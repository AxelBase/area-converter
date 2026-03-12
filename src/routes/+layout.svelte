<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar sticky-top">
    <nav class="container nav-bubble d-flex justify-content-between align-items-center mt-3 py-2 px-4 shadow-sm">
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-wrapper">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img" />
                <span class="brand-text ms-2">AxelBase</span>
            </a>

            <div class="position-relative ms-2" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="bmac-button d-flex align-items-center gap-2"
                    on:click={toggleDropdown}
                >
                    <i class="bi bi-cup-hot-fill"></i>
                    <span class="d-none d-md-inline">Buy me a coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown bubble-pop" transition:fly={{ y: 15, duration: 400 }}>
                        <div class="dropdown-arrow"></div>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank">
                            <span class="amount">$3</span> <span>1 Coffee</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank">
                            <span class="amount">$5</span> <span>2 Coffees</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank">
                            <span class="amount">$10</span> <span>3 Coffees</span>
                        </a>
                        <div class="dropdown-divider"></div>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" class="custom-amount">
                            Own Amount
                        </a>
                        <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
                           on:click={closeDropdown} class="custom-amount crypto-link">
                           <i class="bi bi-currency-bitcoin"></i> Buy via Crypto
                        </a>
                    </div>
                {/if}
            </div>
        </div>

        <ul class="nav-links d-none d-lg-flex m-0 list-unstyled gap-2">
            <li><a href="{base}/">Home</a></li>
            <li><a href="{base}/#about">About</a></li>
            <li><a href="{base}/#how-to-use">How to use</a></li>
            <li><a href="{base}/#faq">FAQ</a></li>
            <li><a href="{base}/blog">Blog</a></li>
        </ul>
    </nav>
</header>

<main class="pb-5 mb-5">
    <slot />
</main>

<footer class="releative pb-3 pointer-events-none">
    <div class="container footer-bubble shadow d-flex flex-column flex-md-row justify-content-between align-items-center py-2 px-4 pointer-events-auto">
        <p class="m-0 fw-medium">© {currentYear} AxelBase Area Converter</p>
        <div class="d-flex gap-4">
            <a href="{base}/privacy" class="footer-link">Privacy</a>
            <a href="{base}/terms" class="footer-link">Terms</a>
        </div>
    </div>
</footer>

<style>
    /* Use variables for colors if not globally defined */
    :global(:root) {
        --brand-lilac: #6d3f5b;
        --brand-lilac-light: #f4eff2;
        --brand-lilac-hover: #824d6d;
    }

    .pointer-events-none { pointer-events: none; }
    .pointer-events-auto { pointer-events: auto; }

    /* Floating Bubbly Navbar */
    .custom-navbar {
        background: transparent;
        z-index: 1050;
    }

    .nav-bubble {
        background: rgba(255, 255, 255, 0.8);
        backdrop-filter: blur(12px);
        -webkit-backdrop-filter: blur(12px);
        border: 1px solid rgba(255, 255, 255, 0.5);
        border-radius: 100px;
        transition: all 0.3s ease;
    }

    .logo-img {
        height: 36px;
        transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    
    .brand-wrapper:hover .logo-img { 
        transform: rotate(15deg) scale(1.1); 
    }

    .brand-text {
        font-weight: 800;
        font-size: 1.4rem;
        color: var(--brand-lilac);
        letter-spacing: -0.5px;
    }

    /* Bubbly Button */
    .bmac-button {
        background: var(--brand-lilac);
        color: white;
        border: none;
        padding: 8px 20px;
        border-radius: 50px;
        font-size: 0.85rem;
        font-weight: 700;
        transition: all 0.3s ease;
        box-shadow: 0 4px 15px rgba(109, 63, 91, 0.25);
    }

    .bmac-button:hover {
        background: var(--brand-lilac-hover);
        transform: scale(1.05);
        box-shadow: 0 6px 20px rgba(109, 63, 91, 0.35);
    }

    /* Dropdown Bubble */
    .bmac-dropdown {
        position: absolute;
        top: 135%;
        left: 0;
        width: 220px;
        background: white;
        border-radius: 24px;
        box-shadow: 0 15px 40px rgba(0,0,0,0.12);
        padding: 12px;
        border: 1px solid var(--brand-lilac-light);
        z-index: 1100;
    }

    .bmac-dropdown a {
        display: flex;
        justify-content: space-between;
        padding: 10px 16px;
        text-decoration: none;
        color: #555;
        border-radius: 15px;
        transition: all 0.2s ease;
        font-size: 0.9rem;
        font-weight: 600;
    }

    .bmac-dropdown a:hover {
        background: var(--brand-lilac-light);
        color: var(--brand-lilac);
        transform: translateX(5px);
    }

    .dropdown-divider {
        height: 1px;
        background: #eee;
        margin: 8px 10px;
    }

    .crypto-link {
        color: #f7931a !important; /* Bitcoin Gold */
        justify-content: center !important;
        gap: 8px;
    }

    /* Nav Links */
    .nav-links a {
        color: #555;
        text-decoration: none;
        font-weight: 700;
        font-size: 0.9rem;
        padding: 8px 16px;
        border-radius: 50px;
        transition: all 0.3s ease;
    }

    .nav-links a:hover {
        color: var(--brand-lilac);
        background: var(--brand-lilac-light);
    }

    /* Floating Bubbly Footer */
    .footer-bubble {
        background: rgba(255, 255, 255, 0.9);
        backdrop-filter: blur(10px);
        border: 1px solid rgba(109, 63, 91, 0.1);
        border-radius: 100px;
        height: auto;
        min-height: 50px;
        font-size: 0.85rem;
        color: #666;
        width: 100%;
        margin: 0 auto;
    }

    .footer-link {
        color: #888;
        text-decoration: none;
        font-weight: 600;
        transition: color 0.3s ease;
    }

    .footer-link:hover {
        color: var(--brand-lilac);
    }

    @media (max-width: 768px) {
        .nav-bubble {
            border-radius: 25px;
            margin: 10px;
        }
        .footer-bubble {
            border-radius: 20px;
            width: 90%;
            text-align: center;
            gap: 10px;
            padding: 15px !important;
        }
    }
</style>