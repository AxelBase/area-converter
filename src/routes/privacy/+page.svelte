<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Area Converter</title>
  <meta name="description" content="Our privacy policy explains why the Area Converter collects no personal data and keeps everything on your device." />
  <meta property="og:title" content="Privacy Policy | Area Converter" />
  <meta property="og:description" content="Our privacy policy explains why the Area Converter collects no personal data and keeps everything on your device." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 12, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Area Converter</strong>, a simple, static, client-side web utility for converting between area units with high precision. We are committed to <strong>maximum privacy</strong>. Because the tool runs entirely in your browser using JavaScript — with no server backend — <strong>we collect, store, transmit, or process zero personal data or user content</strong>. This Privacy Policy explains our practices clearly so you can use the converter with complete confidence.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We do not collect any of the following:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — no names, emails, phone numbers, or addresses</li>
      <li><strong>Device or Network Data</strong> — no IP addresses, browser fingerprints, device IDs, or geolocation</li>
      <li><strong>Input Values</strong> — numbers you enter and units you select stay exclusively in your browser memory</li>
      <li><strong>Usage Analytics</strong> — no tracking of visits, clicks, conversion events, or session duration</li>
      <li><strong>Cookies or Local Identifiers</strong> — the site is stateless and uses no cookies, localStorage, or sessionStorage for tracking</li>
    </ul>
    <p>All calculations happen locally. Nothing is ever sent to us or any third party.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you use the Area Converter:</p>
    <ul>
      <li>You enter a number and choose units from dropdowns</li>
      <li>JavaScript performs the multiplication/division using hardcoded conversion factors</li>
      <li>The result is formatted and displayed instantly in your browser</li>
      <li>Swapping units or changing input recalculates locally with no network activity</li>
    </ul>
    <p>The page may be cached by your browser for offline use, but no user-specific data is persisted or shared.</p>

    <h2>4. Third-Party Services & CDNs</h2>
    <p>We load <strong>Bootstrap CSS and JS</strong> from a public CDN (jsDelivr). These files are static, versioned, and do not contain tracking scripts. No analytics, ads, or personalization services are included. The tool has no integrations with Google, Meta, or any advertising network.</p>

    <h2>5. Data Security</h2>
    <p>Since we do not handle data, the primary security responsibility lies with your device and browser. We recommend:</p>
    <ul>
      <li>Using an up-to-date browser</li>
      <li>Avoiding public computers for sensitive conversions</li>
      <li>Clearing browser cache if sharing the device</li>
    </ul>

    <h2>6. Children’s Privacy</h2>
    <p>The Area Converter is not directed at children under 13. We do not knowingly collect data from children.</p>

    <h2>7. International Users & Compliance</h2>
    <p>Because <strong>no personal data is collected</strong>, the tool is compliant by design with <strong>GDPR</strong>, <strong>CCPA/CPRA</strong>, <strong>POPIA</strong> (South Africa), and similar laws. There is no personal data to access, delete, or port.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may update this policy to reflect site changes. The new version will appear here with an updated effective date.</p>

    <h2>9. Contact</h2>
    <p>Questions about privacy? Reach us at <a href="mailto:privacy@yourdomain.com">privacy@yourdomain.com</a>.</p>

    <p class="italic-note">The Area Converter is built on a <strong>zero-data-collection</strong> foundation. Your conversions remain yours alone.</p>
  </article>
</div>

<style>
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