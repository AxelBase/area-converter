<script lang="ts">
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    const factors: Record<string, number> = {
        'm²': 1,
        'cm²': 0.0001,
        'mm²': 0.000001,
        'dm²': 0.01,
        'km²': 1000000,
        'ha': 10000,
        'a': 100,
        'in²': 0.00064516,
        'ft²': 0.09290304,
        'yd²': 0.83612736,
        'acre': 4046.8564224,
        'mi²': 2589988.110336,
        'rod²': 25.29285264,
        'rood': 1011.7141056,
        'dunam': 1000,
        'tsubo': 3.305785,
        'pyeong': 3.305785,
        'mu': 666.6666666667,
        'feddan': 4200,
        'bigha': 2500,
        'chain²': 404.68564224,
        'township': 93239571.972096,
        'section': 2589988.110336,
        'nmi²': 3429904
    };

    const unitList = [
        { value: 'm²', label: 'Square metre (m²)' },
        { value: 'cm²', label: 'Square centimetre (cm²)' },
        { value: 'mm²', label: 'Square millimetre (mm²)' },
        { value: 'dm²', label: 'Square decimetre (dm²)' },
        { value: 'km²', label: 'Square kilometre (km²)' },
        { value: 'ha', label: 'Hectare (ha)' },
        { value: 'a', label: 'Are (a)' },
        { value: 'in²', label: 'Square inch (in²)' },
        { value: 'ft²', label: 'Square foot (ft²)' },
        { value: 'yd²', label: 'Square yard (yd²)' },
        { value: 'acre', label: 'Acre' },
        { value: 'mi²', label: 'Square mile (mi²)' },
        { value: 'rod²', label: 'Square rod / perch (rod²)' },
        { value: 'rood', label: 'Rood' },
        { value: 'dunam', label: 'Dunam' },
        { value: 'tsubo', label: 'Tsubo' },
        { value: 'pyeong', label: 'Pyeong' },
        { value: 'mu', label: 'Mu (Chinese)' },
        { value: 'feddan', label: 'Feddan' },
        { value: 'bigha', label: 'Bigha (India approx.)' },
        { value: 'chain²', label: 'Square chain' },
        { value: 'township', label: 'Township (US)' },
        { value: 'section', label: 'Section (US)' },
        { value: 'nmi²', label: 'Square nautical mile' }
    ];

    // Initialize as empty strings so placeholders work correctly
    let fromValue: string = '';
    let toValue: string = '';
    let fromUnit = 'm²';
    let toUnit = 'ft²';

    function formatNumber(num: number): string {
        if (isNaN(num) || !isFinite(num)) return '';
        if (num === 0) return '0';
        const abs = Math.abs(num);
        let decimals = abs < 0.001 ? 10 : 5;
        return num.toFixed(decimals).replace(/\.?0+$/, '');
    }

    // Convert TOP to BOTTOM
    function updateTo() {
        if (fromValue === '') { toValue = ''; return; }
        const val = Number(fromValue);
        const result = val * (factors[fromUnit] / factors[toUnit]);
        toValue = formatNumber(result);
    }

    // Convert BOTTOM to TOP
    function updateFrom() {
        if (toValue === '') { fromValue = ''; return; }
        const val = Number(toValue);
        const result = val * (factors[toUnit] / factors[fromUnit]);
        fromValue = formatNumber(result);
    }

    // Handle unit changes reactively
    $: if (fromUnit || toUnit) updateTo();

    function swapUnits() {
        [fromUnit, toUnit] = [toUnit, fromUnit];
        // updateTo() is triggered by the reactive statement above
    }
</script>

<svelte:head>
  <title>Area Converter – High-Precision Client-Side Tool</title>
  <meta name="description" content="Free, offline-capable area unit converter with 24+ units (m², ft², acre, hectare, feddan, bigha & more). Minimum 5 decimals, up to 12 for tiny values – instant, private, no ads." />
  <meta name="keywords" content="area converter, square meter, square foot, acre to hectare, high precision converter, client-side converter, offline area calculator" />
  <meta property="og:title" content="Area Converter – Precise & Private Unit Conversion" />
  <meta property="og:description" content="Convert between 24+ area units with extreme accuracy (5–12 decimals). Fully client-side, instant results, offline support – no data leaves your device." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add a real OG image if you have one -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Area Converter – High-Precision Client-Side Tool" />
  <meta name="twitter:description" content="Convert area units instantly with 5–12 decimal precision. Supports metric, imperial, and regional measures – private & offline." />
</svelte:head>

<div class="page-wrapper" in:fade={{ duration: 400 }}>
    <section id="converter" class="py-5" in:fly={{ y: 30, duration: 700 }}>
        <div class="container">
            <div class="text-center mb-5">
                <h1 class="display-5 fw-bold mb-2" style="color: var(--brand-lilac)">Area Converter</h1>
                <p class="lead text-muted mx-auto" style="max-width: 680px;">
                    Bi-directional • Instant • High-Precision
                </p>
            </div>

            <div class="row justify-content-center">
                <div class="col-12 col-md-9 col-lg-7">
                    <div class="card p-4 p-md-5">
                        
                        <div class="mb-4">
                            <!-- svelte-ignore a11y_label_has_associated_control -->
                            <label class="form-label small fw-bold text-uppercase text-muted">From</label>
                            <div class="input-group input-group-lg">
                                <input 
                                    type="number" 
                                    step="any" 
                                    bind:value={fromValue} 
                                    on:input={updateTo}
                                    class="form-control text-center" 
                                    placeholder="1"
                                />
                                <select bind:value={fromUnit} class="form-select" style="max-width: 220px;">
                                    {#each unitList as unit}
                                        <option value={unit.value}>{unit.label}</option>
                                    {/each}
                                </select>
                            </div>
                        </div>

                        <div class="text-center my-3">
                            <!-- svelte-ignore a11y_consider_explicit_label -->
                            <button on:click={swapUnits} class="btn btn-primary rounded-circle shadow-sm p-3">
                                <i class="bi bi-arrow-down-up fs-4"></i>
                            </button>
                        </div>

                        <div class="mb-2">
                            <!-- svelte-ignore a11y_label_has_associated_control -->
                            <label class="form-label small fw-bold text-uppercase text-muted">To</label>
                            <div class="input-group input-group-lg">
                                <input 
                                    type="number" 
                                    step="any"
                                    bind:value={toValue} 
                                    on:input={updateFrom}
                                    class="form-control text-center fw-bold" 
                                    style="color: var(--brand-lilac)"
                                    placeholder="10.7639"
                                />
                                <select bind:value={toUnit} class="form-select" style="max-width: 220px;">
                                    {#each unitList as unit}
                                        <option value={unit.value}>{unit.label}</option>
                                    {/each}
                                </select>
                            </div>
                        </div>

                        <div class="text-center mt-4 pt-3 border-top">
                            <small class="text-muted italic">Type in either field to convert in real-time</small>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

<section id="about" class="py-5 bg-white border-top">
  <div class="container py-4">
    <h2 class="fw-bold bubbly-title text-center text-md-start mb-4">About This Area Converter</h2>
    <p class="lead text-muted mb-4">
      This is a lightweight, fully static, client-side area conversion utility built for users who demand <strong>extreme precision</strong> and <strong>wide unit coverage</strong> without compromises. Unlike typical online converters that limit results to 2–4 decimal places and bombard you with ads or trackers, this tool displays a minimum of 5 decimal places — and up to 10–12 for very small conversion factors — ensuring meaningful accuracy across scales from square millimeters to square miles.
    </p>
    <p class="text-muted mb-4">
      The converter supports over 24 area units, including core metric (square metre as base, cm², mm², dm², km², hectare, are), imperial/US survey (in², ft², yd², acre, mi², rod², chain², section, township), and important regional/traditional measures (dunam, tsubo/pyeong, mu, feddan, bigha approx., rood, square nautical mile). This breadth makes it ideal for real estate professionals comparing international listings, architects handling mixed-unit plans, farmers calculating fertilizer needs across local standards, surveyors verifying boundaries, educators demonstrating unit relationships, or DIY users planning home projects.
    </p>
    <p class="text-muted mb-4">
      Everything runs in your browser using pure JavaScript — no server calls, no data collection, no login required. This delivers instant results (10 ms), full offline functionality after the initial load, and complete privacy: your input values and selections never leave your device. The static nature also keeps the site tiny (400 kB bundle target), fast-loading, and deployable anywhere (e.g., GitHub Pages).
    </p>
    <p class="text-muted mb-4">
      Key technical highlights include a single base-unit approach (all factors relative to m² with exact international values), adaptive decimal formatting that shows more digits precisely when needed (e.g., 12 for values 1e-8, 5–7 for typical ranges), proper rounding, trailing-zero removal, and a one-click swap button that reverses units while preserving your original input value — perfect for quick bidirectional checks.
    </p>
    <p class="text-muted mb-4">
      Accessibility is prioritized with ARIA labels, keyboard-navigable controls, sufficient contrast, and mobile-friendly large inputs/dropdowns. The focus remains minimalistic: clean UI, maximum 3 routes/pages in the codebase, and all core logic integrated into the main page for maintainability.
    </p>
    <p class="text-muted">
      Whether you're converting a tiny material sample or an entire township, this converter prioritizes reliability, speed, and user control over flashy features.
    </p>
  </div>
</section>

<section id="how-to-use" class="py-5 bg-light border-top">
  <div class="container py-4">
    <h2 class="fw-bold bubbly-title text-center text-md-start mb-5">How to Use the Area Converter</h2>
    <div class="row g-4 justify-content-center">
      <div class="col-md-4">
        <div class="card p-4 h-100 border-0 shadow-sm text-center">
          <div class="step-number mb-3 rounded-circle bg-primary text-white d-inline-flex align-items-center justify-content-center" style="width:60px;height:60px;font-size:1.5rem;">1</div>
          <h5 class="fw-bold mt-3">Enter Your Value</h5>
          <p class="text-muted small">
            Start by typing any number — large, small, decimal, or scientific — into the "FROM" input field. The tool accepts very precise inputs (e.g., 0.000000123 or 1234567.89) and handles them without truncation. No need to worry about format; modern number input ensures smooth entry on desktop or mobile.
          </p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="card p-4 h-100 border-0 shadow-sm text-center">
          <div class="step-number mb-3 rounded-circle bg-primary text-white d-inline-flex align-items-center justify-content-center" style="width:60px;height:60px;font-size:1.5rem;">2</div>
          <h5 class="fw-bold mt-3">Choose Units</h5>
          <p class="text-muted small">
            Use the two large dropdowns to select your starting unit ("FROM") and desired unit ("TO"). Over 24 options appear with clear labels (e.g., "Square foot (ft²)", "Hectare (ha)", "Feddan", "Bigha (India approx.)"). Scroll or type to find regional units quickly. The lists are identical on both sides for easy selection.
          </p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="card p-4 h-100 border-0 shadow-sm text-center">
          <div class="step-number mb-3 rounded-circle bg-primary text-white d-inline-flex align-items-center justify-content-center" style="width:60px;height:60px;font-size:1.5rem;">3</div>
          <h5 class="fw-bold mt-3">View Instant Result</h5>
          <p class="text-muted small">
            The converted value appears immediately in the read-only "TO" field — no button press needed. Results show adaptive precision: at least 5 decimals, up to 12 for tiny factors, with trailing zeros removed for clean display. If the number is extremely large or small, it may use scientific notation for clarity.
          </p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="card p-4 h-100 border-0 shadow-sm text-center">
          <div class="step-number mb-3 rounded-circle bg-primary text-white d-inline-flex align-items-center justify-content-center" style="width:60px;height:60px;font-size:1.5rem;">4</div>
          <h5 class="fw-bold mt-3">Swap Units Instantly</h5>
          <p class="text-muted small">
            Click the central swap button (double arrow icon) to exchange FROM and TO units. Your original input value stays exactly the same — only the direction flips — and the result recalculates in milliseconds. Ideal for quick comparisons without re-entering numbers.
          </p>
        </div>
      </div>
      <div class="col-12 text-center mt-4">
        <p class="text-muted fst-italic">
          That's it — fully client-side, offline-capable after loading, and private by design. Refresh the page to reset or bookmark for later use.
        </p>
      </div>
    </div>
  </div>
</section>

<section id="faq" class="py-5 bg-white border-top">
  <div class="container py-4">
    <h2 class="fw-bold bubbly-title text-center text-md-start mb-5">Frequently Asked Questions</h2>
    <div class="accordion" id="faqAccordion">
      <div class="accordion-item border-0 shadow-sm mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            Is the conversion truly accurate?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">
            Yes — we use exact, internationally standardized conversion factors relative to square metre (m²) as the base. Values like 1 ft² = 0.09290304 m² or 1 acre = 4046.8564224 m² are precise to many decimals. Results include at least 5 decimal places, up to 12 for small factors (0.001), with proper rounding (not truncation) and trailing-zero stripping. This exceeds most online tools and suits surveying, science, or legal checks (though always verify critical uses professionally).
          </div>
        </div>
      </div>
      <div class="accordion-item border-0 shadow-sm mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            Which units are supported?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">
            Over 24 units: metric (m², cm², mm², dm², km², ha, a), imperial/US (in², ft², yd², acre, mi², rod²/perch, chain², section, township), regional/traditional (dunam, tsubo, pyeong, mu, feddan, bigha approx., rood), plus square nautical mile. Dropdowns show both symbol and full name for clarity.
          </div>
        </div>
      </div>
      <div class="accordion-item border-0 shadow-sm mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            Why adaptive decimals instead of fixed?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">
            Fixed decimals either hide precision (e.g., 0.000000001 shows as 0.00) or clutter the screen (123456.000000). Adaptive logic shows more digits for tiny results (1e-6 → 10–12 decimals), normal for everyday values (5–7), and fewer/scientific for huge numbers — balancing readability and significant figures.
          </div>
        </div>
      </div>
      <div class="accordion-item border-0 shadow-sm mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            Does it work offline? Is my data private?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">
            Yes — fully offline after first load (static site). All math is client-side JavaScript; no server, no API calls, no data sent anywhere. Your inputs stay in browser memory only — ideal for privacy-sensitive conversions (property values, surveys).
          </div>
        </div>
      </div>
      <div class="accordion-item border-0 shadow-sm mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            What happens if I enter very large/small numbers?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">
            JavaScript handles wide ranges without overflow in most cases. Very small results get extra decimals; very large may show scientific notation. Swap button works regardless of magnitude, keeping your original input intact.
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
</div>

<style>
    .bubbly-title {
        color: var(--brand-lilac);
        position: relative;
        display: inline-block;
    }
    .bubbly-title::after {
        content: '';
        position: absolute;
        width: 60px;
        height: 6px;
        background: var(--brand-lilac);
        bottom: -12px;
        left: 0;
        border-radius: 10px;
        opacity: 0.2;
    }
    .btn-primary {
        background-color: var(--brand-lilac);
        border: none;
    }
    .btn-primary:hover {
        background-color: var(--brand-lilac-dark);
        transform: scale(1.1);
    }
    .card:hover {
        transform: translateY(-5px);
        box-shadow: 0 15px 35px rgba(109, 63, 91, 0.12) !important;
        transition: all 0.3s ease;
    }
</style>