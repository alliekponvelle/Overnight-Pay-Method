<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 25 - The Overnight Pay Method | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero { background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92)); color: #fff; border-radius: 8px; padding: 34px; box-shadow: var(--shadow); position: relative; overflow: hidden; }
    .hero:after { content: ""; position: absolute; right: -78px; top: -82px; width: 260px; height: 260px; border: 2px solid rgba(217, 164, 65, 0.36); transform: rotate(20deg); }
    .eyebrow { display: inline-flex; background: rgba(217, 164, 65, 0.18); border: 1px solid rgba(217, 164, 65, 0.45); color: #ffe3a0; border-radius: 8px; padding: 7px 11px; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 900px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 880px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .copy-button { appearance: none; border: 0; border-radius: 8px; background: var(--gold); color: #241332; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-family: inherit; font-size: 14px; font-weight: 900; line-height: 1; min-height: 42px; padding: 12px 14px; text-decoration: none; }
    .quick-links a:hover, .copy-button:hover { background: #f1c761; }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card { background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.18); border-radius: 8px; padding: 18px; min-height: 126px; }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section { margin-top: 24px; background: rgba(255, 255, 255, 0.88); border: 1px solid var(--line); border-radius: 8px; padding: 28px; box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08); }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 900px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number { width: 64px; height: 64px; border-radius: 8px; background: linear-gradient(135deg, var(--violet), var(--rose)); color: #fff; display: grid; place-items: center; font-size: 24px; font-weight: 900; box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22); }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); margin-top: 14px; }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
    }
  </style>
</head>
<body>
  <main class="page">
    <section class="hero">
      <span class="eyebrow">Module 25</span>
      <h1>The Overnight Pay Method</h1>
      <p class="subtitle">Build systems that pay you while you sleep: digital products, affiliate links, print on demand, content royalties, memberships, licensing, and automated sales funnels.</p>
      <nav class="quick-links" aria-label="Quick links">
        <a href="#lessons">Lessons</a>
        <a href="#launch-plan">30-Day Plan</a>
        <a href="#copy-tools">Copy Tools</a>
        <a href="#resources">Resource Links</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>Core Idea</strong>Create assets once, then connect them to platforms and automations that keep selling.</div>
        <div class="hero-card"><strong>Best For</strong>Creators, service providers, theme pages, digital sellers, and anyone building long-term online income.</div>
        <div class="hero-card"><strong>Main Result</strong>A custom passive income stack built around your skills, your content, and your audience.</div>
      </div>
    </section>

    <section class="section" id="welcome">
      <h2>Welcome to Module 25</h2>
      <p class="section-intro">Most people trade time for money. You work, you get paid. You stop working, the money stops. The Overnight Pay Method is different. It is about building income systems, not just income streams, that can keep generating revenue when you are offline.</p>
      <div class="callout"><strong>Truth check:</strong> passive income is not magic. It takes upfront work, setup, testing, and maintenance. The goal is not zero work. The goal is a system where your income is no longer tied only to your active hours.</div>
    </section>

    <section class="section" id="lessons">
      <h2>Lessons</h2>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. What is the Overnight Pay Method?</a>
        <a class="lesson-link" href="#lesson-2">2. The 6 passive income pillars</a>
        <a class="lesson-link" href="#lesson-3">3. Digital products</a>
        <a class="lesson-link" href="#lesson-4">4. Automated sales systems</a>
        <a class="lesson-link" href="#lesson-5">5. Affiliate marketing</a>
        <a class="lesson-link" href="#lesson-6">6. Content royalties</a>
        <a class="lesson-link" href="#lesson-7">7. Print on demand</a>
        <a class="lesson-link" href="#lesson-8">8. Memberships</a>
        <a class="lesson-link" href="#lesson-9">9. Licensing and resale rights</a>
        <a class="lesson-link" href="#lesson-10">10. Stacking your system</a>
        <a class="lesson-link" href="#lesson-11">11. Tools</a>
        <a class="lesson-link" href="#lesson-12">12. Consistency</a>
        <a class="lesson-link" href="#lesson-13">13. Protecting and scaling</a>
        <a class="lesson-link" href="#launch-plan">14. 30-Day launch plan</a>
      </div>

      <article class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lesson-1">1</a></div>
        <div>
          <h3>What Is the Overnight Pay Method?</h3>
          <p>The Overnight Pay Method means your income is not dependent on you being present. Instead of getting paid only when you work, you build assets and systems that can keep selling, delivering, and collecting payment automatically.</p>
          <table>
            <thead><tr><th>Active Income</th><th>Passive or Automated Income</th></tr></thead>
            <tbody>
              <tr><td>You work, then you earn.</td><td>The system works, then you earn.</td></tr>
              <tr><td>Stops when you stop.</td><td>Can continue while you rest.</td></tr>
              <tr><td>Time is the limit.</td><td>Systems are scalable.</td></tr>
              <tr><td>One client equals one paycheck.</td><td>One product can create unlimited sales.</td></tr>
              <tr><td>Coaching, freelance, VA work.</td><td>Digital products, affiliates, royalties, POD, licensing.</td></tr>
            </tbody>
          </table>
          <h4>The 3 ingredients of real passive income</h4>
          <ol>
            <li><strong>A product or asset:</strong> something created once that can be sold, licensed, viewed, streamed, or downloaded repeatedly.</li>
            <li><strong>A platform or distribution channel:</strong> somewhere people can find it, such as TikTok, Pinterest, YouTube, Etsy, Gumroad, KDP, or your email list.</li>
            <li><strong>Automation:</strong> a setup that handles discovery, delivery, payment, follow-up, or fulfillment without constant manual work.</li>
          </ol>
        </div>
      </article>

      <article class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lesson-2">2</a></div>
        <div>
          <h3>The 6 Passive Income Pillars</h3>
          <p>Most successful creators do not use only one income source. They build 2-4 pillars first, then stack more once the foundation is working.</p>
          <div class="two-col">
            <div class="card"><span class="tag">Pillar 1</span><h3>Digital Products</h3><p>eBooks, guides, templates, presets, Notion dashboards, Canva templates, printables, courses, workbooks, swipe files, and prompt packs.</p></div>
            <div class="card"><span class="tag">Pillar 2</span><h3>Affiliate Marketing</h3><p>Recommend products you use and earn a commission when people buy through your link.</p></div>
            <div class="card"><span class="tag">Pillar 3</span><h3>Print on Demand</h3><p>Sell designs on shirts, mugs, journals, totes, and other physical products without holding inventory.</p></div>
            <div class="card"><span class="tag">Pillar 4</span><h3>Content Royalties</h3><p>Earn through YouTube ads, blog ads, stock photos, stock video, music royalties, podcast affiliate links, or platform payouts.</p></div>
            <div class="card"><span class="tag">Pillar 5</span><h3>Memberships</h3><p>Recurring revenue from communities, templates, premium newsletters, exclusive content, or subscription resource drops.</p></div>
            <div class="card"><span class="tag">Pillar 6</span><h3>Licensing</h3><p>Sell rights to use, rebrand, resell, or white-label your content, templates, curriculum, or systems.</p></div>
          </div>
        </div>
      </article>

      <article class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lesson-3">3</a></div>
        <div>
          <h3>Digital Products: Your Foundation</h3>
          <p>Digital products are the backbone of the Overnight Pay Method because they have low overhead, instant delivery, strong margins, and can sell repeatedly without inventory.</p>
          <table>
            <thead><tr><th>Product Type</th><th>Price Range</th><th>Best Platform</th><th>Effort</th></tr></thead>
            <tbody>
              <tr><td>eBook or guide</td><td>$7-$47</td><td>Gumroad, Etsy, Payhip</td><td>Medium</td></tr>
              <tr><td>Canva template</td><td>$5-$25</td><td>Etsy, Creative Market, Payhip</td><td>Low-medium</td></tr>
              <tr><td>Notion dashboard</td><td>$10-$47</td><td>Gumroad, Etsy</td><td>Medium</td></tr>
              <tr><td>Course or mini-course</td><td>$27-$197</td><td>Skool, Kajabi, Gumroad</td><td>High</td></tr>
              <tr><td>Preset pack</td><td>$10-$35</td><td>Gumroad, Etsy</td><td>Low</td></tr>
              <tr><td>Swipe file or prompt pack</td><td>$9-$29</td><td>Gumroad, Etsy</td><td>Low</td></tr>
              <tr><td>Printable set</td><td>$3-$15</td><td>Etsy</td><td>Low</td></tr>
              <tr><td>Resource bundle</td><td>$17-$57</td><td>Gumroad, Payhip</td><td>Medium</td></tr>
            </tbody>
          </table>
          <h4>How to choose your first product</h4>
          <ol>
            <li>What do people in your niche constantly ask about?</li>
            <li>What have you figured out that others are still struggling with?</li>
            <li>What could you document, organize, or teach in a PDF, checklist, template, or mini-course?</li>
          </ol>
          <div class="callout">Your first product does not need to be huge. A clear $17 solution that solves one specific problem can outsell a messy $97 bundle.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lesson-4">4</a></div>
        <div>
          <h3>Setting Up Automated Sales Systems</h3>
          <p>Creating the product is only half the equation. The other half is the automated path that takes someone from "never heard of you" to "purchased."</p>
          <div class="script-box">Free content -> Landing page -> Email opt-in -> Email sequence -> Sale -> Upsell</div>
          <h4>The 5-part sales system</h4>
          <ol>
            <li><strong>Free content:</strong> TikToks, Reels, Pinterest pins, YouTube videos, blog posts, or Threads that attract the right person.</li>
            <li><strong>Lead magnet:</strong> a free checklist, template, sample, mini guide, or free chapter in exchange for an email address.</li>
            <li><strong>Landing page:</strong> a simple page on Stan Store, Beacons, Gumroad, Payhip, Carrd, or your own site.</li>
            <li><strong>Email sequence:</strong> 3-5 automated emails that welcome, teach, build trust, and pitch the paid product.</li>
            <li><strong>Thank-you page or upsell:</strong> after purchase, offer a related product, bundle, or next step.</li>
          </ol>
          <table>
            <thead><tr><th>Email</th><th>Timing</th><th>Purpose</th></tr></thead>
            <tbody>
              <tr><td>Email 1</td><td>Day 0</td><td>Deliver the freebie and welcome them.</td></tr>
              <tr><td>Email 2</td><td>Day 1</td><td>Share your story and who you help.</td></tr>
              <tr><td>Email 3</td><td>Day 3</td><td>Provide a useful tip, tutorial, or resource.</td></tr>
              <tr><td>Email 4</td><td>Day 5</td><td>Introduce the paid product.</td></tr>
              <tr><td>Email 5</td><td>Day 7</td><td>Handle objections, share proof, and give the final call-to-action.</td></tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lesson-5">5</a></div>
        <div>
          <h3>Affiliate Marketing on Autopilot</h3>
          <p>Affiliate marketing means recommending products or services and earning a commission when someone buys through your tracking link. It works best when your recommendation is tied to content, tutorials, results, or tools you actually use.</p>
          <h4>The overnight affiliate strategy</h4>
          <ol>
            <li>Create content around products you genuinely use.</li>
            <li>Place your affiliate link in your bio, captions, blog posts, product pages, and emails.</li>
            <li>Build a "Resources" or "Tools I Use" page with your links organized by category.</li>
            <li>Send a "tools I use" email to your list.</li>
            <li>Let older content keep working. Evergreen tutorials can keep sending clicks for months or years.</li>
          </ol>
          <table>
            <thead><tr><th>Program Type</th><th>Best For</th><th>Important Note</th></tr></thead>
            <tbody>
              <tr><td>Amazon Associates</td><td>Kitchen, books, tools, home, lifestyle, beauty, creator gear.</td><td>Commission rates vary by product category and can change.</td></tr>
              <tr><td>Affiliate networks</td><td>ShareASale, Impact, Rakuten, CJ, Digistore24, ClickBank.</td><td>Each merchant sets its own terms, cookie window, and payout rules.</td></tr>
              <tr><td>Creator tools</td><td>Canva, email tools, course platforms, website builders, editing tools.</td><td>Recurring or software commissions can be powerful, but verify current terms.</td></tr>
              <tr><td>Brand direct</td><td>Your favorite niche-specific companies.</td><td>Often best once you have content proof and an engaged audience.</td></tr>
            </tbody>
          </table>
          <div class="callout">Affiliate disclosure matters. Tell people when you may earn a commission. Clear disclosure builds trust and helps keep your business compliant.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lesson-6">6</a></div>
        <div>
          <h3>Content Royalties and Platform Income</h3>
          <p>This pillar rewards you for content you have already created. One video, blog post, stock photo, sound, or tutorial can earn long after it is published.</p>
          <div class="two-col">
            <div class="card">
              <h3>YouTube Ad Revenue</h3>
              <p>YouTube Partner Program eligibility can be reached through long-form or Shorts thresholds. The official YouTube Help page currently lists paths including 1,000 subscribers plus either 4,000 valid public watch hours in the last 12 months or 10 million valid public Shorts views in the last 90 days.</p>
            </div>
            <div class="card">
              <h3>Blog Ad Revenue</h3>
              <p>Blogs can earn through Google AdSense, Mediavine, Raptive, affiliate links, and sponsored posts. Food, finance, lifestyle, travel, parenting, and business content can become strong long-term traffic assets.</p>
            </div>
          </div>
          <table>
            <thead><tr><th>Platform</th><th>Content Type</th><th>Income Model</th></tr></thead>
            <tbody>
              <tr><td>Shutterstock</td><td>Photos, videos, illustrations</td><td>Contributor royalties per download.</td></tr>
              <tr><td>Adobe Stock</td><td>Photos, videos, illustrations, vectors</td><td>Contributor royalties based on license type.</td></tr>
              <tr><td>Getty Images / iStock</td><td>Photos and videos</td><td>Royalty model with approval standards.</td></tr>
              <tr><td>Pond5</td><td>Video, music, sound effects</td><td>Licensing royalties.</td></tr>
              <tr><td>DistroKid + music platforms</td><td>Music</td><td>Streaming and royalty payouts.</td></tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lesson-7">7</a></div>
        <div>
          <h3>Print on Demand: The Silent Income Machine</h3>
          <p>Print on demand lets you sell physical products without buying inventory. You upload a design. When someone orders, the platform prints, packages, and ships. You earn the margin or royalty.</p>
          <h4>Best POD platforms</h4>
          <ul>
            <li><strong>Amazon Merch on Demand:</strong> large marketplace, application required.</li>
            <li><strong>Redbubble:</strong> beginner-friendly marketplace with many product types.</li>
            <li><strong>Printify + Etsy:</strong> more control over pricing, listings, and branding.</li>
            <li><strong>Printful + Shopify:</strong> stronger option for a branded storefront.</li>
            <li><strong>TeePublic:</strong> useful for niche and fan-style designs, while following trademark rules.</li>
          </ul>
          <h4>What sells on POD</h4>
          <ul>
            <li>Faith-based and inspirational quotes.</li>
            <li>Niche humor for parents, nurses, teachers, gamers, fitness communities, and hobby groups.</li>
            <li>Motivational content for specific communities.</li>
            <li>Cultural pride designs.</li>
            <li>Aesthetic minimalist designs and seasonal gift products.</li>
          </ul>
          <div class="callout">POD is a catalog game. Five designs rarely create a business. Hundreds of targeted designs give you more surface area for search and sales.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lesson-8">8</a></div>
        <div>
          <h3>Memberships and Recurring Revenue</h3>
          <p>Recurring revenue is powerful because one member can pay every month instead of buying once. The game is not just getting members. The game is keeping them.</p>
          <table>
            <thead><tr><th>Model</th><th>What Members Get</th><th>Platforms</th></tr></thead>
            <tbody>
              <tr><td>Community membership</td><td>Community, training library, Q&A, challenges, accountability.</td><td>Skool, Circle, Kajabi.</td></tr>
              <tr><td>Content subscription</td><td>Exclusive posts, videos, behind-the-scenes, early access.</td><td>Patreon, Substack, Beehiiv.</td></tr>
              <tr><td>Template subscription</td><td>Monthly templates, prompts, swipe files, or design drops.</td><td>Gumroad, Patreon, Skool, Payhip.</td></tr>
              <tr><td>Premium newsletter</td><td>Deep weekly insights, research, tutorials, or niche strategy.</td><td>Substack, Beehiiv, Kit.</td></tr>
            </tbody>
          </table>
          <h4>Setup steps</h4>
          <ol>
            <li>Choose the platform.</li>
            <li>Define exactly what members get each month.</li>
            <li>Set your price based on the value and effort required.</li>
            <li>Create one month of content before launching.</li>
            <li>Promote in your content and email list.</li>
            <li>Deliver consistently and ask members what they need next.</li>
          </ol>
        </div>
      </article>

      <article class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lesson-9">9</a></div>
        <div>
          <h3>Licensing and White Label Rights</h3>
          <p>Licensing lets you create content, templates, systems, or curriculum and sell rights for other people to use, rebrand, or resell it.</p>
          <div class="two-col">
            <div class="card"><h3>PLR</h3><p>Private Label Rights usually allow buyers to edit, rebrand, and use the product as their own, based on your license terms.</p></div>
            <div class="card"><h3>MRR</h3><p>Master Resell Rights usually allow buyers to resell the product and sometimes pass along resale rights, based on your license terms.</p></div>
            <div class="card"><h3>White Label</h3><p>A business pays to use your system, templates, course, or content under their brand.</p></div>
            <div class="card"><h3>Commercial Use</h3><p>Buyers can use your asset to create client work or business products, but may not always be allowed to resell the source file.</p></div>
          </div>
          <h4>What every license needs</h4>
          <ul>
            <li>What buyers can do.</li>
            <li>What buyers cannot do.</li>
            <li>Whether resale is allowed.</li>
            <li>Whether editing and rebranding are allowed.</li>
            <li>Whether buyers can pass rights to their customers.</li>
            <li>Refund rules and support expectations.</li>
          </ul>
        </div>
      </article>

      <article class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lesson-10">10</a></div>
        <div>
          <h3>Stacking Your Passive Income System</h3>
          <p>The real power comes from combining pillars into one ecosystem where each part feeds the next.</p>
          <div class="script-box">TikTok content
  -> Bio link
  -> Digital product + affiliate links + membership
  -> Email freebie
  -> Automated welcome/sales sequence
  -> Upsell or bundle
  -> POD store and YouTube/blog content for long-term income</div>
          <table>
            <thead><tr><th>Stack Level</th><th>What It Includes</th><th>Realistic Monthly Goal</th></tr></thead>
            <tbody>
              <tr><td>Starter</td><td>One digital product plus affiliate links.</td><td>$100-$500/month</td></tr>
              <tr><td>Intermediate</td><td>3-5 products, email list, affiliates, POD store.</td><td>$500-$2,000/month</td></tr>
              <tr><td>Full stack</td><td>Products, membership, affiliates, funnel, POD, and content monetization.</td><td>$2,000-$10,000+/month</td></tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="lesson" id="lesson-11">
        <div class="lesson-number"><a href="#lesson-11">11</a></div>
        <div>
          <h3>Tools to Run Your Overnight Pay System</h3>
          <p>You do not need expensive tools to start. Use simple tools first, then upgrade when your income supports it.</p>
          <table>
            <thead><tr><th>Need</th><th>Tools</th><th>Use</th></tr></thead>
            <tbody>
              <tr><td>Product delivery</td><td>Gumroad, Payhip, Etsy</td><td>Sell digital products and automate delivery.</td></tr>
              <tr><td>Email marketing</td><td>Kit, MailerLite, Flodesk, Beehiiv</td><td>Collect emails and send automated sequences.</td></tr>
              <tr><td>Landing pages</td><td>Stan Store, Beacons, Carrd</td><td>Build a link-in-bio or simple sales page.</td></tr>
              <tr><td>Content creation</td><td>Canva, Notion, Google Docs, CapCut</td><td>Create products, templates, posts, and videos.</td></tr>
              <tr><td>POD</td><td>Printify, Printful, Redbubble, Amazon Merch on Demand</td><td>Sell physical products without inventory.</td></tr>
              <tr><td>Automation</td><td>Zapier, Make, Later, Buffer</td><td>Connect tools and schedule content.</td></tr>
            </tbody>
          </table>
        </div>
      </article>

      <article class="lesson" id="lesson-12">
        <div class="lesson-number"><a href="#lesson-12">12</a></div>
        <div>
          <h3>Building the Habit: Consistency Over Virality</h3>
          <p>The Overnight Pay Method does not work from one viral post. It works from consistent, compounding effort.</p>
          <h4>What consistency looks like</h4>
          <ul>
            <li>Add 1 new digital product per month.</li>
            <li>Upload 3-5 new POD designs per week.</li>
            <li>Post content that naturally mentions your products and affiliate links.</li>
            <li>Grow your email list by 10-50 people per week.</li>
            <li>Optimize existing products based on clicks, sales, and feedback.</li>
          </ul>
          <h4>Why most people fail</h4>
          <ul>
            <li>They create one product and quit after two weeks.</li>
            <li>They skip the email list.</li>
            <li>They promote once and assume the product failed.</li>
            <li>They chase shortcuts instead of building systems.</li>
          </ul>
          <div class="callout">You win by treating this like a business, not a lottery. Build the asset, connect the system, promote consistently, and improve what data proves is working.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-13">
        <div class="lesson-number"><a href="#lesson-13">13</a></div>
        <div>
          <h3>Protecting and Scaling Your Passive Income</h3>
          <p>Once income starts coming in, protect it and scale what is working.</p>
          <div class="two-col">
            <div class="card">
              <h3>Protect Your Income</h3>
              <ul>
                <li>Keep backups of all products and content.</li>
                <li>Read platform terms of service.</li>
                <li>Do not rely on one platform for all income.</li>
                <li>Build your email list.</li>
                <li>Use separate business finances.</li>
              </ul>
            </div>
            <div class="card">
              <h3>Scale What Works</h3>
              <ul>
                <li>Review sales data monthly.</li>
                <li>Make more products like your bestsellers.</li>
                <li>Increase traffic to proven offers.</li>
                <li>Test bundles and higher price points.</li>
                <li>Reinvest into design, VA support, or ads.</li>
              </ul>
            </div>
          </div>
          <h4>Email list scale moves</h4>
          <ul>
            <li>Run a free challenge that requires email signup.</li>
            <li>Create a higher-value lead magnet.</li>
            <li>Partner with other creators for list swaps or bundle events.</li>
            <li>Use ads to drive opt-ins, then let email sell after trust is built.</li>
          </ul>
        </div>
      </article>
    </section>

    <section class="section" id="launch-plan">
      <h2>30-Day Overnight Pay Method Launch Plan</h2>
      <p class="section-intro">Use this action plan to launch your first passive income system in 30 days.</p>
      <table>
        <thead><tr><th>Day</th><th>Action</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Choose your 2 primary income pillars.</td></tr>
          <tr><td>2</td><td>Decide on your first digital product topic.</td></tr>
          <tr><td>3-5</td><td>Create your first digital product: PDF, template, checklist, guide, or mini training.</td></tr>
          <tr><td>6</td><td>Upload to Gumroad, Payhip, or Etsy and set up delivery.</td></tr>
          <tr><td>7</td><td>Set up your email capture and create a free lead magnet.</td></tr>
          <tr><td>8</td><td>Create your Stan Store, Beacons, or Carrd link-in-bio page.</td></tr>
          <tr><td>9-10</td><td>Write your 5-email welcome/sales sequence and activate it.</td></tr>
          <tr><td>11</td><td>Sign up for 2-3 affiliate programs in your niche.</td></tr>
          <tr><td>12-13</td><td>Upload 10 designs to Redbubble, Printify/Etsy, or another POD platform.</td></tr>
          <tr><td>14</td><td>Update every bio link to point to your store or freebie.</td></tr>
          <tr><td>15-17</td><td>Create 6 pieces of content that mention your product naturally.</td></tr>
          <tr><td>18</td><td>Write and send your first email to your list.</td></tr>
          <tr><td>19</td><td>Post a "tools I use" or resource piece with affiliate links.</td></tr>
          <tr><td>20</td><td>Create a Pinterest board or blog post linking to your product.</td></tr>
          <tr><td>21</td><td>Engage with your audience and invite people to your email list.</td></tr>
          <tr><td>22</td><td>Review analytics: clicks, opt-ins, sales, comments, and saves.</td></tr>
          <tr><td>23</td><td>Start creating your second digital product.</td></tr>
          <tr><td>24</td><td>Add an upsell or related offer to your product thank-you page.</td></tr>
          <tr><td>25</td><td>Upload 5 more POD designs.</td></tr>
          <tr><td>26</td><td>Send a value email with a soft product pitch.</td></tr>
          <tr><td>27</td><td>Research whether a membership model fits your audience.</td></tr>
          <tr><td>28</td><td>Document what is working as your ongoing system.</td></tr>
          <tr><td>29-30</td><td>Plan Month 2: new products, new content, new traffic, and new optimization.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="copy-tools">
      <h2>Copy Tools</h2>
      <p class="section-intro">Use these templates to help students build their own system faster.</p>
      <div class="copy-row">
        <h3>Passive Income Stack Builder</h3>
        <button class="copy-button" data-copy="stack-template">Copy</button>
      </div>
      <div class="script-box" id="stack-template">My 2 starter pillars are:
1. [Digital product / affiliate / POD / membership / royalties / licensing]
2. [Digital product / affiliate / POD / membership / royalties / licensing]

My first product or asset:
[Describe the asset]

My traffic channel:
[TikTok / Instagram / Pinterest / YouTube / Blog / Email]

My automation:
[Email sequence / instant delivery / link-in-bio / scheduled content / upsell]</div>

      <div class="copy-row" style="margin-top: 18px;">
        <h3>5-Email Sales Sequence</h3>
        <button class="copy-button" data-copy="email-template">Copy</button>
      </div>
      <div class="script-box" id="email-template">Email 1: Deliver the freebie and welcome them.
Email 2: Share your story and who you help.
Email 3: Teach one useful tip or quick win.
Email 4: Introduce the paid product and explain the result.
Email 5: Answer objections, share proof, and invite them to buy.</div>

      <div class="copy-row" style="margin-top: 18px;">
        <h3>Product CTA</h3>
        <button class="copy-button" data-copy="cta-template">Copy</button>
      </div>
      <div class="script-box" id="cta-template">If you want the full system, grab the guide in my bio. It gives you the steps, templates, and checklist so you can set this up without guessing.</div>
    </section>

    <section class="section" id="checklist">
      <h2>Overnight Pay Method Checklist</h2>
      <div class="two-col">
        <div class="card">
          <h3>Passive Income Stack</h3>
          <ul class="checklist">
            <li>Digital product created and live.</li>
            <li>Email list set up with lead magnet.</li>
            <li>5-email welcome sequence automated.</li>
            <li>Link-in-bio updated with products and affiliate links.</li>
            <li>2-3 affiliate programs joined.</li>
            <li>POD store set up with 10+ designs.</li>
            <li>Content consistently driving traffic to products.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Monthly Maintenance</h3>
          <ul class="checklist">
            <li>Add 1 new digital product.</li>
            <li>Add 5+ new POD designs.</li>
            <li>Send 2-4 emails to your list.</li>
            <li>Review what is selling and optimize.</li>
            <li>Check affiliate dashboards for opportunities.</li>
            <li>Engage with community or membership members.</li>
          </ul>
        </div>
      </div>
      <div class="callout"><strong>Signs the system is working:</strong> sales notifications arrive while you are offline, your email list grows without constant manual effort, affiliate commissions show up from older content, and monthly income increases without matching time increases.</div>
    </section>

    <section class="section" id="resources">
      <h2>Resource Links</h2>
      <div class="three-col">
        <div class="card">
          <h3>YouTube Monetization</h3>
          <p><a href="https://support.google.com/youtube/answer/72851" target="_blank" rel="noopener">YouTube Partner Program eligibility</a></p>
        </div>
        <div class="card">
          <h3>Amazon Programs</h3>
          <p><a href="https://affiliate-program.amazon.com/welcome/compensation" target="_blank" rel="noopener">Amazon Associates commission statement</a></p>
          <p><a href="https://kdp.amazon.com/en_US/earn" target="_blank" rel="noopener">Amazon KDP royalty overview</a></p>
        </div>
        <div class="card">
          <h3>Reminder</h3>
          <p>Commission rates, platform rules, and monetization thresholds change. Always check each platform before publishing exact numbers in your academy.</p>
        </div>
      </div>
    </section>

    <footer class="footer">
      <p>Module 25 - The Creator Plug Academy | Next: Module 26 - Mompreneur Zone</p>
    </footer>
  </main>

  <script>
    document.querySelectorAll("[data-copy]").forEach((button) => {
      button.addEventListener("click", async () => {
        const target = document.getElementById(button.getAttribute("data-copy"));
        if (!target) return;
        await navigator.clipboard.writeText(target.innerText.trim());
        const original = button.innerText;
        button.innerText = "Copied";
        setTimeout(() => { button.innerText = original; }, 1600);
      });
    });
  </script>
</body>
</html>
