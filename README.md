body {
  background: linear-gradient(135deg, #f7f9ff 0%, #ffffff 50%, #fff5f8 100%);
  min-height: 100vh;
}

body {
  background-image: url("bg.jpg");
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  background-repeat: no-repeat;
}

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nameeskhan - IT Support Engineer</title>
<style>
  :root { --accent: #1f4e79; --text: #222; --muted: #555; --line: #d0d7de; }
  * { box-sizing: border-box; }
  body { font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif; color: var(--text); line-height: 1.5; margin: 0; background: #f4f6f8; }
  .page { max-width: 860px; margin: 32px auto; background: #fff; padding: 40px 44px; box-shadow: 0 1px 4px rgba(0,0,0,.08); }
  header { display: flex; gap: 28px; align-items: center; border-bottom: 3px solid var(--accent); padding-bottom: 20px; }
  header img { width: 130px; height: 130px; object-fit: cover; border-radius: 8px; flex-shrink: 0; }
  h1 { margin: 0; font-size: 2.2em; letter-spacing: 1px; color: var(--accent); }
  .title { font-weight: 600; margin: 4px 0; }
  .meta { color: var(--muted); font-size: .95em; }
  .contact { margin-left: auto; font-size: .95em; line-height: 1.9; }
  .contact a { color: var(--accent); text-decoration: none; }
  h2 { font-size: 1.05em; text-transform: uppercase; letter-spacing: 1.5px; color: var(--accent); border-bottom: 1px solid var(--line); padding-bottom: 4px; margin: 28px 0 14px; }
  .summary { margin: 0; }
  .keys { background: #eef3f8; border-radius: 6px; padding: 14px 18px; margin-top: 18px; }
  .keys strong { color: var(--accent); }
  .keys ul { margin: 6px 0 0; padding-left: 18px; }
  .skills { display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 6px 16px; padding: 0; list-style: none; }
  .skills li::before { content: "▸ "; color: var(--accent); }
  .job { margin-bottom: 22px; }
  .job-head { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 4px; }
  .job-title { font-weight: 700; }
  .company { font-style: italic; color: var(--muted); }
  .dates { color: var(--muted); font-size: .95em; white-space: nowrap; }
  .sub { font-weight: 600; margin: 10px 0 2px; color: var(--accent); font-size: .95em; }
  ul.bullets { margin: 4px 0 0; padding-left: 20px; }
  ul.bullets li { margin-bottom: 3px; }
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
  .two-col h3 { font-size: 1em; margin: 0 0 6px; }
  .cert li { margin-bottom: 4px; }
  .footer-note { margin-top: 30px; font-style: italic; color: var(--muted); font-size: .9em; border-top: 1px solid var(--line); padding-top: 10px; }
  @media (max-width: 640px) {
    .page { padding: 24px 20px; margin: 0; box-shadow: none; }
    header { flex-direction: column; align-items: flex-start; }
    .contact { margin-left: 0; }
    .two-col { grid-template-columns: 1fr; }
    .job-head { flex-direction: column; }
  }
  @media print {
    body { background: #fff; }
    .page { box-shadow: none; margin: 0; padding: 0; max-width: none; }
    a { color: #000; text-decoration: none; }
    .job, .two-col { break-inside: avoid; }
  }
</style>
</head>
<body>
<div class="page">

<header>
  <img src="photo.jpeg" alt="Nameeskhan">
  <div>
    <h1>NAMEESKHAN</h1>
    <div class="title">IT Support Engineer | Technical Support</div>
    <div class="meta">9+ Years · Dubai, UAE · Open to Relocation</div>
  </div>
  <div class="contact">
    📞 +971 544 599 756<br>
    ✉ <a href="mailto:mnameesdawood@gmail.com">mnameesdawood@gmail.com</a><br>
    🔗 <a href="https://linkedin.com/in/nameeskhan">linkedin.com/in/nameeskhan</a><br>
    📍 Al Muteena, Dubai, UAE
  </div>
</header>

<section>
  <h2>Profile</h2>
  <p class="summary">CISSP-certified Senior IT Support Engineer delivering enterprise-grade infrastructure, ERP systems, and cybersecurity solutions across UAE pharmaceutical and construction sectors. Proven in SAP Business One, Microsoft Dynamics 365, Azure
