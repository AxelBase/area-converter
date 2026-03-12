<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Area Converter</title>
  <meta name="description" content="Terms of use for the Area Converter – a free, client-side, high-precision area unit conversion tool." />
  <meta property="og:title" content="Terms and Conditions | Area Converter" />
  <meta property="og:description" content="Terms of use for the Area Converter – a free, client-side, high-precision area unit conversion tool." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 12, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Area Converter</strong> (the "Service"), you agree to be bound by these Terms and Conditions ("Terms"). If you do not agree, do not use the Service. These Terms form a legally binding agreement between you and the operator of this static site.</p>

    <h2>2. Description of Service</h2>
    <p>The Area Converter is a <strong>free, client-side-only</strong> web utility that performs area unit conversions in your browser. It supports 24+ units with adaptive high-precision formatting (5–12 decimal places). No account, registration, or personal data is required.</p>

    <h2>3. No Data Collection</h2>
    <p>All input values, unit selections, and results remain on your device. We do not collect, store, or transmit any user data. See our <a href="{base}/privacy">Privacy Policy</a> for details.</p>

    <h2>4. Permitted Use</h2>
    <p>You may use the Service for:</p>
    <ul>
      <li>Personal, educational, or professional area conversions</li>
      <li>Non-commercial purposes</li>
      <li>Offline use after the page has loaded (via browser cache)</li>
    </ul>
    <p>You may not:</p>
    <ul>
      <li>Use the Service for illegal activities</li>
      <li>Attempt to reverse-engineer, copy, or redistribute the conversion logic for commercial gain without permission</li>
      <li>Introduce malware, scripts, or automated access that burdens the static hosting</li>
    </ul>

    <h2>5. Accuracy & Limitations</h2>
    <p>The conversion factors are based on internationally accepted standards and are believed to be accurate. However, <strong>we provide no warranty</strong> regarding precision for legal, surveying, or financial purposes. Always verify critical measurements with professional tools or authorities. Results depend on correct unit selection and browser JavaScript execution.</p>

    <h2>6. No Warranty & Limitation of Liability</h2>
    <p>The Service is provided "as is" without warranties of any kind, express or implied. We are not liable for any damages — direct, indirect, incidental, consequential, or punitive — arising from use or inability to use the Service, even if advised of the possibility.</p>

    <h2>7. Intellectual Property</h2>
    <p>The design, layout, and JavaScript logic are © [Your Name/Company] or licensed appropriately. You may not reproduce or distribute the site for profit without written permission. Open-source libraries (e.g., SvelteKit, Bootstrap) retain their own licenses.</p>

    <h2>8. Changes to Terms</h2>
    <p>We may update these Terms at any time. Continued use after changes constitutes acceptance of the revised Terms.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site operator resides, without regard to conflict-of-law principles.</p>

    <p class="italic-note">Thank you for using the Area Converter — a lightweight, private tool for precise area calculations.</p>
  </article>
</div>

<style>
  /* Identical style block as the Privacy Policy file above */
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>