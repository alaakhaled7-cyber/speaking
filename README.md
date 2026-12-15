<!DOCTYPE html>
<html lang="en" translate="no" class="notranslate">
<head>
<title>Speak Up · Listening &amp; Speaking</title>
<meta name="google" content="notranslate">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --navy:#26547C; --navy-deep:#183A57; --red:#E11D2A; --red-dark:#B8141F; --cyan:#22A6DD;
    --paper:#F3F6F9; --line:#D9E1E8; --ink:#1B2733; --muted:#5B6B7A; --white:#FFFFFF;
    --ok:#1E7F4F; --ok-bg:#E4F4EB; --warn-bg:#FDECEC;
  }
  *{box-sizing:border-box}
  html,body{margin:0;background:var(--paper);color:var(--ink);font:15px/1.55 'Poppins',system-ui,-apple-system,'Segoe UI',Arial,sans-serif}
  a{color:var(--navy)}
  button,input,select{font:inherit}
  :focus-visible{outline:3px solid var(--cyan);outline-offset:2px}
  .wrap{max-width:1080px;margin:0 auto;padding:0 20px}
  .gapbox{background:#FDECEC;border-left:4px solid #E11D2A;border-radius:8px;padding:8px 12px;margin:0 0 12px}
  .gapbox summary{cursor:pointer}
  .examrules{background:#FFF4E5;border-left:4px solid #E0A100;border-radius:8px;padding:10px 14px;margin:0 0 14px}
  .examrules ul{margin:6px 0 0 18px;padding:0}
  .revtag{display:inline-block;background:#EEF2F6;color:#183A57;border-radius:99px;padding:0 8px;font-size:12px;font-weight:600;font-style:normal}

  /* header */
  header{background:var(--white);border-bottom:4px solid var(--navy)}
  .brand{display:flex;align-items:center;gap:16px;padding:14px 0}
  .brand img{width:56px;height:56px;border-radius:8px;flex:none}
  .brand .su{margin-left:auto}
  a.brand{text-decoration:none;color:inherit;cursor:pointer}
  a.brand:hover h1, a.brand:focus-visible h1{text-decoration:underline}
  .brand h1{margin:0;font-size:22px;font-weight:700;color:var(--navy);line-height:1.2}
  .brand p{margin:2px 0 0;color:var(--muted);font-size:13px}

  main{padding:28px 0 60px}
  h2{font-size:20px;margin:0 0 12px;color:var(--navy-deep)}

  /* level picker */
  .levels{display:flex;flex-wrap:wrap;gap:10px;margin:0 0 26px}
  .levels button{border:2px solid var(--navy);background:var(--white);color:var(--navy);padding:9px 20px;border-radius:999px;font-weight:600;cursor:pointer}
  .levels button[aria-pressed="true"]{background:var(--navy);color:var(--white)}

  /* open-now panel — the one bold element */
  .now{background:var(--navy);color:var(--white);border-radius:14px;padding:28px 30px;margin-bottom:34px;position:relative;overflow:hidden}
  .now::after{content:"";position:absolute;right:-60px;top:-60px;width:220px;height:220px;border-radius:50%;border:26px solid rgba(34,166,221,.25)}
  .now .tag{display:inline-block;background:var(--red);color:#fff;font-weight:600;font-size:13px;padding:3px 12px;border-radius:999px;margin-bottom:12px}
  .now h3{margin:0;font-size:30px;line-height:1.2;font-weight:700;max-width:28ch}
  .now .lessons{margin:8px 0 22px;color:#D6E4F0;max-width:60ch}
  .start{display:inline-block;background:var(--red);color:#fff;text-decoration:none;font-weight:600;font-size:17px;padding:13px 28px;border-radius:10px;position:relative;z-index:1}
  .start:hover{background:var(--red-dark)}
  .none{background:var(--white);border:2px dashed var(--line);border-radius:14px;padding:22px 26px;margin-bottom:34px;color:var(--muted)}
  .none strong{color:var(--ink)}

  /* term list */
  .term{list-style:none;margin:0;padding:0;background:var(--white);border:1px solid var(--line);border-radius:12px}
  .term li{display:grid;grid-template-columns:64px 1fr auto;gap:16px;align-items:center;padding:14px 18px;border-top:1px solid var(--line)}
  .term li:first-child{border-top:0}
  .wk{width:52px;height:52px;border-radius:50%;background:var(--paper);display:grid;place-items:center;text-align:center;line-height:1.05}
  .wk small{display:block;font-size:10px;color:var(--muted)}
  .wk b{font-size:18px;color:var(--navy)}
  .term .t{font-weight:600}
  .term .l{font-size:13px;color:var(--muted)}
  .pill{font-size:12px;font-weight:600;padding:4px 12px;border-radius:999px;white-space:nowrap}
  .pill.open{background:var(--ok-bg);color:var(--ok)}
  .pill.closed{background:var(--paper);color:var(--muted)}
  .term li.is-open{background:#F7FBFF}

  footer{border-top:1px solid var(--line);padding:18px 0;color:var(--muted);font-size:13px}
  footer .wrap{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}

  /* instructor */
  .card{background:var(--white);border:1px solid var(--line);border-radius:12px;padding:24px}
  .signin{max-width:420px;margin:10px auto}
  label{display:block;font-weight:500;font-size:14px;margin:14px 0 6px}
  input,select{width:100%;padding:10px 12px;border:1.5px solid var(--line);border-radius:8px;background:#fff;color:var(--ink)}
  .btn{text-decoration:none;display:inline-block;border:0;background:var(--navy);color:#fff;font-weight:600;padding:10px 18px;border-radius:8px;cursor:pointer}
  .btn:hover{background:var(--navy-deep)}
  .btn.ghost{background:transparent;color:var(--navy);border:1.5px solid var(--navy)}
  .btn.red{background:var(--red)} .btn.red:hover{background:var(--red-dark)}
  .btn[disabled]{opacity:.55;cursor:wait}
  .err{background:var(--warn-bg);color:var(--red-dark);border-radius:8px;padding:10px 12px;margin-top:14px;font-size:14px}
  .bar{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:18px}
  .bar h2{margin:0}
  .bar .sp{flex:1}
  .muted{color:var(--muted);font-size:13px}

  .star{display:inline-block;margin-top:2px;font-size:12px;font-weight:700;color:#8a5a00;background:#FFF4D6;border-radius:999px;padding:1px 8px;white-space:nowrap}
  .chsec{border:2px dashed #E3B341;border-radius:12px;padding:6px 16px 10px;margin-top:22px;background:#FFFBF0}
  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-bottom:18px}
  .stat{background:var(--white);border:1px solid var(--line);border-radius:12px;padding:14px 18px}
  .stat b{display:block;font-size:26px;color:var(--navy);line-height:1.2}
  .stat span{font-size:13px;color:var(--muted)}
  .stat.todo b{color:var(--red)}

  .filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-bottom:14px}
  .filters label{margin:0 0 4px;font-size:12px;color:var(--muted)}
  .tablewrap{overflow-x:auto;background:var(--white);border:1px solid var(--line);border-radius:12px}
  table{border-collapse:collapse;width:100%;font-size:14px}
  th,td{padding:10px 12px;text-align:left;border-bottom:1px solid var(--line);white-space:nowrap}
  th{background:var(--paper);font-weight:600;font-size:13px;color:var(--navy-deep);position:sticky;top:0}
  td.n,th.n{text-align:right}
  tr:last-child td{border-bottom:0}
  .mark{border:0;background:var(--red);color:#fff;font-weight:600;border-radius:6px;padding:4px 12px;cursor:pointer;font-size:13px}
  .marked{border:0;background:none;color:var(--navy);font-weight:600;cursor:pointer;text-decoration:underline;font-size:14px;padding:0}
  .empty{padding:30px;text-align:center;color:var(--muted)}

  .tabs{display:flex;gap:6px;margin-bottom:18px;border-bottom:2px solid var(--line)}
  .tabs button{border:0;background:none;padding:10px 16px;font-weight:600;color:var(--muted);cursor:pointer;border-bottom:3px solid transparent;margin-bottom:-2px}
  .tabs button[aria-selected="true"]{color:var(--navy);border-bottom-color:var(--red)}

  .ctl li{grid-template-columns:64px 1fr auto auto}
  .switch{border:1.5px solid var(--navy);background:#fff;color:var(--navy);border-radius:8px;padding:6px 14px;font-weight:600;cursor:pointer;font-size:13px}
  .switch.on{background:var(--ok);border-color:var(--ok);color:#fff}

  /* marking drawer */
  .scrim{position:fixed;inset:0;background:rgba(24,58,87,.45);display:none}
  .drawer{position:fixed;top:0;right:0;height:100%;width:min(560px,100%);background:#fff;transform:translateX(100%);visibility:hidden;transition:transform .25s ease,visibility 0s linear .25s;display:flex;flex-direction:column}
  .drawer.show{transform:none;visibility:visible;box-shadow:-8px 0 30px rgba(0,0,0,.15);transition:transform .25s ease}
  .scrim.show{display:block}
  .drawer header{border:0;background:var(--navy);color:#fff;padding:18px 22px}
  .drawer header h3{margin:0;font-size:18px}
  .drawer header p{margin:2px 0 0;font-size:13px;color:#D6E4F0}
  .drawer .body{padding:20px 22px;overflow-y:auto;flex:1}
  .essay{white-space:pre-wrap;background:var(--paper);border-radius:10px;padding:16px;line-height:1.7;max-width:70ch}
  .scores{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0 4px}
  .scores button{width:48px;height:48px;border-radius:10px;border:2px solid var(--line);background:#fff;font-weight:700;font-size:17px;cursor:pointer;color:var(--ink)}
  .scores button[aria-pressed="true"]{border-color:var(--navy);background:var(--navy);color:#fff}
  .drawer .foot{padding:16px 22px;border-top:1px solid var(--line);display:flex;gap:10px;justify-content:flex-end}

  .spark{vertical-align:middle}
  .chg{font-size:12px;font-weight:600;margin-left:6px}
  .chg.up{color:var(--ok)} .chg.down{color:var(--red-dark)} .chg.flat{color:var(--muted)}
  .meter{display:inline-block;width:56px;height:7px;background:var(--line);border-radius:9px;overflow:hidden;vertical-align:middle;margin-right:8px}
  .meter i{display:block;height:100%;background:var(--navy)}
  .skills{display:flex;gap:4px}
  .skills span{font-size:11px;font-weight:600;padding:2px 6px;border-radius:6px;background:var(--paper);color:var(--navy-deep)}
  .skills span.low{background:var(--warn-bg);color:var(--red-dark)}
  .status{font-size:12px;font-weight:600;padding:3px 10px;border-radius:999px;white-space:nowrap}
  .status.s0{background:var(--warn-bg);color:var(--red-dark)} .status.s1{background:#E6EEF6;color:var(--navy)} .status.s2{background:var(--ok-bg);color:var(--ok)}
  tr.prow{cursor:pointer} tr.prow:hover td{background:#F7FBFF}
  tr.detail td{background:var(--paper);white-space:normal}
  .qchips{display:flex;flex-wrap:wrap;gap:8px}
  .qchips span{background:#fff;border:1px solid var(--line);border-radius:8px;padding:4px 10px;font-size:13px}
  .qchips span.miss{border-color:var(--red);color:var(--red-dark)}
  textarea.comment{width:100%;min-height:80px;padding:10px 12px;border:1.5px solid var(--line);border-radius:8px;font:inherit}
  /* ── quiz paper (exam template) ── */
  .paper{background:var(--white);border:1px solid var(--line);border-radius:12px;padding:26px 30px;margin-bottom:18px}
  .cover{display:grid;grid-template-columns:70px 1fr 70px;gap:16px;align-items:center;margin-bottom:6px}
  .cover img{width:64px;height:64px;border-radius:8px}
  .cover table{border-collapse:collapse;width:100%;max-width:420px;margin:0 auto;font-size:14px}
  .cover td{border:1px solid #9AA8B5;padding:4px 10px;white-space:normal;text-align:left}
  .cover td:first-child{font-weight:600;width:48%}
  .cover tr:last-child td{border-bottom:1px solid #9AA8B5}
  .secbar{background:#DADDE1;text-align:center;font-weight:700;padding:8px;margin:26px -30px 18px;font-size:16px}
  .qitem{margin:0 0 18px}
  .qitem .qt{font-weight:600;margin-bottom:6px}
  .qitem .qt i{font-weight:400;color:var(--muted);font-size:13px}
  .opt{display:flex;gap:10px;align-items:flex-start;padding:7px 10px;border-radius:8px;cursor:pointer;border:1.5px solid transparent;max-width:640px}
  .opt:hover{background:var(--paper)}
  .opt input{margin-top:5px;accent-color:var(--navy);width:auto;flex:none}
  .opt.sel{border-color:var(--navy);background:#EEF3F8}
  .passage{background:var(--paper);border-left:4px solid var(--navy);border-radius:8px;padding:16px 20px;margin-bottom:18px;line-height:1.75;max-width:72ch}
  .passage h3{margin:0 0 8px;font-size:17px;text-align:center}
  .passage p{margin:0 0 10px}
  .bank{font-style:italic;margin:6px 0 12px} .bank b{font-style:normal}
  .dline{margin:6px 0;line-height:2.1}
  .dline select{width:auto;display:inline-block;padding:4px 8px;margin:0 3px;font-size:14px;border:1.5px solid var(--navy);border-radius:6px}
  .dline select.empty{border-style:dashed;color:var(--muted)}
  .topic{border:1.5px solid var(--line);border-radius:10px;padding:12px 16px;margin:10px 0;cursor:pointer;display:block;max-width:720px}
  .topic.sel{border-color:var(--navy);background:#EEF3F8}
  .topic b{color:var(--navy-deep)} .topic ul{margin:6px 0 0;padding-left:20px;font-size:14px}
  .topic input{accent-color:var(--navy);margin-right:6px;width:auto;display:inline-block;vertical-align:middle}
  textarea.essay-in{width:100%;min-height:220px;padding:14px;border:1.5px solid var(--line);border-radius:10px;font:15px/1.7 'Poppins',sans-serif;margin-top:10px}
  .wc{font-size:13px;margin-top:4px;color:var(--muted)} .wc.ok{color:var(--ok);font-weight:600} .wc.bad{color:var(--red-dark);font-weight:600}
  .details{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:4px 14px}
  .missing{outline:2px solid var(--red);outline-offset:4px;border-radius:8px}
  .qbar{position:sticky;bottom:0;background:var(--navy-deep);color:#fff;border-radius:12px 12px 0 0;padding:12px 18px;display:flex;align-items:center;gap:16px;flex-wrap:wrap;margin-top:10px;z-index:3}
  .qbar .timer{font-weight:700;font-size:18px;font-variant-numeric:tabular-nums}
  .qbar .timer.low{color:#FFB4B8}
  .qbar .sp{flex:1}
  .modal{position:fixed;inset:0;background:rgba(24,58,87,.5);display:grid;place-items:center;z-index:10;padding:20px}
  .modal .box{background:#fff;border-radius:14px;padding:24px;max-width:440px;width:100%}
  .modal h3{margin:0 0 8px;color:var(--navy-deep)}
  .modal .row{display:flex;gap:10px;justify-content:flex-end;margin-top:18px}
  /* ── results ── */
  .hero{background:var(--navy);color:#fff;border-radius:14px;padding:26px 30px;margin-bottom:18px;display:flex;gap:26px;align-items:center;flex-wrap:wrap}
  .hero .big{font-size:52px;font-weight:700;line-height:1}
  .hero .big small{font-size:22px;font-weight:500;color:#D6E4F0}
  .hero .parts{display:flex;gap:10px;flex-wrap:wrap}
  .hero .parts span{background:rgba(255,255,255,.12);border-radius:10px;padding:8px 14px;font-size:14px}
  .hero .parts b{display:block;font-size:18px}
  .rv{border:1px solid var(--line);border-radius:10px;padding:12px 16px;margin-bottom:10px;border-left:5px solid var(--ok)}
  .rv.no{border-left-color:var(--red)}
  .rv .qt{font-weight:600}
  .rv .o{padding:3px 8px;border-radius:6px;margin:2px 0;font-size:14px;max-width:640px}
  .rv .o.right{background:var(--ok-bg);color:var(--ok);font-weight:600}
  .rv .o.wrong{background:var(--warn-bg);color:var(--red-dark);text-decoration:line-through}
  .rv .why{font-size:14px;margin-top:6px;color:var(--ink);background:var(--paper);border-radius:8px;padding:8px 12px}
  .rv .why::before{content:"Why: ";font-weight:600}
  .aibox{white-space:pre-wrap;background:var(--paper);border-radius:10px;padding:16px;line-height:1.7;max-width:76ch}
  .spin{display:inline-block;width:16px;height:16px;border:3px solid var(--line);border-top-color:var(--navy);border-radius:50%;animation:sp 1s linear infinite;vertical-align:-3px;margin-right:8px}
  @keyframes sp{to{transform:rotate(360deg)}}
  @media print{ header, footer, .qbar, .noprint{display:none!important} body{background:#fff} .paper{border:0} }
  @media (max-width:640px){ .paper{padding:18px} .secbar{margin:22px -18px 16px} .cover{grid-template-columns:44px 1fr 44px} .cover img{width:44px;height:44px} .hero .big{font-size:40px} }
  .covers{background:#EEF3F8;border:1px solid #C9D7E6;border-left:5px solid var(--navy);border-radius:10px;padding:12px 16px;margin:0 0 18px;font-size:14px;line-height:1.6}
  .covers .ck{font-weight:700;color:var(--navy-deep);font-size:13px;text-transform:uppercase;letter-spacing:.04em;margin-bottom:2px}
  .now .covers{background:rgba(255,255,255,.1);border-color:rgba(255,255,255,.25);border-left-color:var(--cyan);color:#fff;margin:10px 0 20px;max-width:620px}
  .now .covers .ck{color:#D6E4F0}
  .ovgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(330px,1fr));gap:14px}
  .ov{background:#fff;border:1px solid var(--line);border-radius:12px;padding:16px 18px}
  .ov h3{margin:0 0 2px;font-size:16px;color:var(--navy-deep)}
  .diff{font-size:12px;font-weight:700;padding:2px 10px;border-radius:999px}
  .diff.Easy{background:var(--ok-bg);color:var(--ok)} .diff.Medium{background:#FFF4E5;color:#8A4B00} .diff.Hard{background:var(--warn-bg);color:var(--red-dark)}
  .bars{margin:10px 0} .bars div{display:flex;align-items:center;gap:8px;font-size:13px;margin:3px 0} .bars span.l{width:150px;color:var(--muted)}
  .ov ol{margin:6px 0 0;padding-left:18px;font-size:13px} .ov ol li{margin:4px 0} .ov .rule{color:var(--muted);font-style:italic}
  .tchips{display:flex;flex-wrap:wrap;gap:6px;margin:6px 0 10px}
  .tchips span{font-size:12px;padding:4px 10px;border-radius:999px;background:var(--ok-bg);color:var(--ok);font-weight:600}
  .tchips span.mid{background:#FFF4E5;color:#8A4B00} .tchips span.low{background:var(--warn-bg);color:var(--red-dark)}
  .wlist{margin:4px 0 10px;padding-left:20px;font-size:14px} .wlist li{margin:3px 0}
  .workon{font-size:12px;color:var(--ink);max-width:260px;white-space:normal}
  .inspick{background:#fff;border:1px solid var(--line);border-radius:14px;padding:22px 24px;margin:0 0 22px}
  .inspick h2{margin:0 0 6px} .inspick select{max-width:420px;margin:10px 0 14px}
  .insbar{display:flex;align-items:center;gap:10px;flex-wrap:wrap;background:#EEF3F8;border-radius:10px;padding:10px 14px;margin:0 0 20px;font-size:14px}
  .insbar b{color:var(--navy-deep)} .insbar a{cursor:pointer}
  .notebox{background:#FFF8E1;border:1px solid #F1D48A;border-left:5px solid #E0A100;border-radius:10px;padding:12px 16px;margin:0 0 16px}
  .notebox b{color:#6B4A00} .notecell{font-size:12px;color:#6B4A00;margin-top:4px}
  .ctlbox{border:1px solid var(--line);border-radius:12px;padding:14px 16px;margin:0 0 14px;background:#fff}
  .ctlbox h3{margin:0 0 8px;font-size:15px;color:var(--navy-deep)}
  .ctlrow{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin:6px 0}
  .ctlrow select,.ctlrow input{width:auto;min-width:120px}
  .lvtabs{display:flex;flex-wrap:wrap;gap:8px;margin:4px 0 6px}.lvtabs button{border:1.5px solid var(--line);background:#fff;border-radius:12px;padding:8px 14px;cursor:pointer;font:inherit;font-weight:700;color:var(--navy);text-align:left}
  .lvtabs button small{display:block;font-weight:400;color:var(--muted);font-size:12px}.lvtabs button.on{border-color:var(--navy);background:var(--navy);color:#fff}.lvtabs button.on small{color:#D9E1E8}
  .wkcard{background:#fff;border:1px solid var(--line);border-radius:12px;padding:12px 14px;margin:8px 0}.wkhead{display:flex;gap:12px;justify-content:space-between;align-items:flex-start}
  .wkcard .t{font-weight:700}.wkcard .l{font-size:13px;color:var(--muted);margin-top:2px}.gbtns{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px;align-items:center}
  .gbtn{border:1.5px solid var(--line);background:#F3F6F9;border-radius:999px;padding:6px 14px;cursor:pointer;font:inherit;font-size:13px;color:var(--muted)}
  .gbtn b{color:var(--navy)}.gbtn.on{border-color:var(--ok);background:var(--ok-bg);color:var(--ok)}.gbtn.on b{color:var(--ok)}
  .chipx{display:inline-flex;gap:6px;align-items:center;background:#EEF3F8;border-radius:999px;padding:3px 6px 3px 12px;font-size:13px;margin:3px 4px 3px 0}
  .chipx button{border:0;background:#fff;border-radius:999px;cursor:pointer;padding:2px 8px}
  .classlist textarea{width:100%;min-height:150px;font-family:inherit}
  .viewas{background:#FFF4E5;border:1px solid #F1C27D;border-radius:10px;padding:10px 14px;margin:0 0 16px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;color:#6B3A00}
  .viewas b{color:#6B3A00}
  .plan{background:#FDECEE;border:1px solid #F3B6BC;border-left:6px solid var(--red);border-radius:12px;padding:16px 20px;margin:0 0 16px}
  .plan h3{margin:0 0 4px;color:var(--red-dark);font-size:18px}
  .plan h4{margin:14px 0 4px;color:var(--navy-deep);font-size:14px}
  .plan ul,.plan ol{margin:4px 0 0;padding-left:20px} .plan li{margin:6px 0}
  .plan .ex{display:block;font-size:13px;color:var(--muted);margin-top:2px}
  .plan .ex b{color:var(--ink)}
  .fixrule{background:#fff;border:1px solid var(--line);border-radius:12px;padding:16px 18px;margin:0 0 14px}
  .fixrule h3{margin:0 0 10px;font-size:15px;color:var(--navy-deep)}
  .fixq{margin:12px 0 4px;font-weight:600} .fixq small{font-weight:400;color:var(--muted)}
  .tplan{margin-top:10px;font-size:13px;border-left:3px solid var(--red);background:#fff;padding:10px 12px;border-radius:8px}.tplan h4{margin:0 0 6px;font-size:14px}.tplan>div{margin:4px 0}
  .cmlist{margin:6px 0 0 18px;padding:0;font-size:13px}.cmlist li{margin:6px 0}
  .fixopts{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0}
  .fixopts button{border:2px solid var(--line);background:#fff;border-radius:10px;padding:8px 14px;cursor:pointer;font:inherit}
  .fixopts button.ok{border-color:var(--ok);background:var(--ok-bg);color:var(--ok);font-weight:700}
  .fixopts button.no{border-color:var(--red);background:var(--warn-bg);color:var(--red-dark);text-decoration:line-through}
  .fixwhy{font-size:13px;margin:4px 0 0;color:var(--ink)} .fixwhy b{color:var(--ok)}
  .examgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:12px;margin:0 0 16px}
  .flag{display:inline-block;background:#FFF4E5;color:#8A4B00;border-radius:999px;padding:2px 9px;font-size:12px;font-weight:600;cursor:help}
  .flags{background:#FFF4E5;border-radius:10px;padding:12px 16px;margin:0 0 14px;color:#6B3A00}
  .flags li{margin:3px 0}
  .notice{background:#EEF3F8;border-left:4px solid var(--navy);border-radius:8px;padding:10px 14px;font-size:14px;margin-bottom:18px}
  details.more{margin-top:18px} details.more summary{cursor:pointer;font-weight:600;color:var(--navy-deep);font-size:17px;margin-bottom:10px}
  .toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--ink);color:#fff;padding:10px 18px;border-radius:8px;font-size:14px;display:none}
  .loading{color:var(--muted);padding:30px 0}

  @media (max-width:640px){
    .brand h1{font-size:18px} .brand img{width:44px;height:44px}
    .now{padding:22px} .now h3{font-size:24px}
    .term li{grid-template-columns:52px 1fr;} .term li .pill{grid-column:2;justify-self:start}
    .wk{width:44px;height:44px}
    .stats{grid-template-columns:1fr 1fr 1fr} .stat b{font-size:20px} .stats[style]{grid-template-columns:1fr 1fr !important}
  }
  @media (prefers-reduced-motion:reduce){ .drawer{transition:none} }

  .ls2{border:2px solid var(--red, #E11D2A)}
  .lsplan li{margin:6px 0}
  .lsclock{font-size:18px;margin:14px 0 8px}.lsclock b{font-size:26px;color:var(--navy-deep,#26547C)}
  .lsrec{font-weight:700;color:#B8141F;margin:6px 0}.lsrec .dot{display:inline-block;width:12px;height:12px;border-radius:50%;background:#E11D2A;margin-right:6px;animation:lsb 1s infinite}
  @keyframes lsb{50%{opacity:.2}}
  .meter{height:10px;background:#EEF1F6;border-radius:99px;overflow:hidden;margin:4px 0 8px}.meter div{height:100%;width:0;background:linear-gradient(90deg,#32D583,#FDB022,#F04438);transition:width .1s}
  .lsheard{min-height:54px;background:#F9FAFB;border:1px dashed var(--line);border-radius:10px;padding:8px 10px;margin:6px 0 10px;font-size:15px}
  .lsq{font-size:18px;font-weight:700;margin:6px 0}.lshelp{margin:4px 0 8px 18px}.lsread p{font-size:19px;line-height:1.6;margin:8px 0}
  .lsreadrv{font-size:17px;line-height:1.9}.okw{color:#1E7F4F}.missw{color:#B8141F;text-decoration:underline wavy}
  .lswords{display:flex;flex-wrap:wrap;gap:6px}.lsword{border:1px solid var(--line);background:#fff;border-radius:99px;padding:6px 12px;font:inherit;cursor:pointer}
  .lsscores{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin:8px 0 12px}.lsscores div{background:#F3F6F9;border-radius:10px;padding:8px;text-align:center}.lsscores b{display:block;font-size:20px}.lsscores span{font-size:12px;color:var(--muted)}
  @media (max-width:560px){.lsscores{grid-template-columns:repeat(3,1fr)}}
  .lsans{margin:10px 0}
  .fbtab{font-size:13px}.fbtab th{white-space:normal;vertical-align:bottom;line-height:1.25}.fbtab td,.fbtab th{padding-left:8px;padding-right:8px}
  .fbcard{background:#FFF8E6;border:2px solid #E0A100;border-radius:12px;padding:14px 18px;margin:14px 0}.fbcard h3{margin:0;color:#8A5A00}.fbcard.req{background:#FDECEC;border-color:var(--red)}.fbcard.req h3{color:var(--red-dark)}.reqtag{display:inline-block;background:var(--red);color:#fff;border-radius:99px;padding:0 8px;font-size:12px;vertical-align:middle}
  .fbcard.done{background:#E4F4EB;border-color:var(--ok);padding:10px 16px}
  .fbscale{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin-top:6px}
  .fbopt{display:flex;flex-direction:column;align-items:center;gap:2px;border:1px solid var(--line);border-radius:10px;padding:8px 4px;cursor:pointer;text-align:center;background:#fff}
  .fbopt input{position:absolute;opacity:0;pointer-events:none}.fbopt .face{font-size:24px}.fbopt .fl{font-size:11px;line-height:1.2;color:var(--muted)}
  .fbopt.sel{border-color:var(--navy);background:#EAF1F7;box-shadow:0 0 0 2px var(--navy) inset}.fbopt.sel .fl{color:var(--navy-deep);font-weight:600}
  .retakebox{background:#FDECEC;border:2px solid var(--red);border-radius:12px;padding:14px 18px;margin:14px 0}
  .retakebox h3{margin:0 0 6px;color:var(--red-dark)}
  .retakebox a.start{margin-top:6px}
  .pill.donep{background:#E4F4EB;color:#1E7F4F;font-weight:700}
  section.now.done{border-color:#1E7F4F}
  section.now.done .tag{background:#1E7F4F}
  a.start.ghostlink{background:#fff;color:var(--navy);border:2px solid var(--navy)}.lshelpbox{background:#F3F6F9;border-radius:10px;padding:10px 14px;margin:10px 0}.lshelpbox ol{margin:6px 0 0 18px;padding:0}.lshelpbox li{margin:4px 0}.aibox.good{background:#ECFDF3;border-color:#ABEFC6;margin-top:6px}
  mark{background:#FEF0C7;border-bottom:2px solid #F79009;padding:0 2px;border-radius:3px}
</style>
</head>
<body translate="no" class="notranslate">
<header>
  <a class="wrap brand" id="homeLink" href="#" title="Back to the home page">
    <img src="data:image/png;base64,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" alt="Speak Up Language Institute">
    <div>
      <h1 id="pageTitle">Listening &amp; Speaking</h1>
      <p>Speak Up Language Institute, Sinai University Kantara</p>
    </div>
    <img class="su" src="data:image/png;base64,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" alt="Sinai University">
  </a>
</header>

<main><div class="wrap" id="app"><p class="loading">Loading…</p></div></main>

<footer><div class="wrap" id="foot"></div><div class="wrap" style="font-size:11px;color:var(--muted);padding-top:0">Website version 6 Nov 2026</div></footer>

<div class="scrim" id="scrim"></div>
<aside class="drawer" id="drawer" aria-hidden="true"></aside>
<div class="toast" id="toast" role="status"></div>

<script>
window.LS_EXTERNAL = true;
var PRM = new URLSearchParams(location.search);
var API = PRM.get('api') || window.LOADER_API || '', QUIZKEY = PRM.get('quiz') || '', SID = (PRM.get('sid') || '').replace(/[^A-Za-z0-9\-]/g, '');
if (!/^https:\/\/script\.google\.com\/(a\/macros\/[^\/]+|macros)\/s\/[\w-]+\/(exec|dev)$/.test(API)) API = '';
QUIZKEY = QUIZKEY.replace(/[^A-Za-z0-9\-]/g, '');
var BASE = API, SPEAKPAGE = location.origin + location.pathname;
var app = document.getElementById('app');
var state = {};
function esc(s){ return String(s == null ? '' : s).replace(/[&<>"']/g, function(c){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]; }); }
function toast(msg){ var t=document.getElementById('toast'); t.textContent=msg; t.style.display='block'; clearTimeout(toast._t); toast._t=setTimeout(function(){ t.style.display='none'; }, 3000); }
function errMsg(e){
  var m = (e && e.message) || (e ? String(e) : ''); m = m.replace(/^Error:\s*/, '');
  if (m.indexOf('ID_LOCKED') > -1) return 'This Student ID is already used on another phone or browser. If it is your own ID, ask your instructor to unlock it, then try again. Using another student\'s ID is not allowed and is recorded.';
  if (!m || /undefined|null|Failed to fetch|NetworkError|Load failed|Unexpected token|JSON/i.test(m)) return 'The connection to the website failed. Check your internet and press the button again, or refresh the page. Your answers on this page are kept.';
  return m;
}
function lstore(k, v){ try{ if (v === undefined) return localStorage.getItem(k); if (v === null) localStorage.removeItem(k); else localStorage.setItem(k, v); }catch(e){ return null; } }
function modal(html, okText, onOk){
  var m = document.createElement('div'); m.className = 'modal';
  m.innerHTML = '<div class="box" role="dialog" aria-modal="true">' + html + '<div class="row"><button class="btn ghost" id="mcancel">Go back</button><button class="btn red" id="mok">' + okText + '</button></div></div>';
  document.body.appendChild(m);
  document.getElementById('mcancel').onclick = function(){ m.remove(); };
  document.getElementById('mok').onclick = function(){ m.remove(); onOk(); };
}
function uniq(arr){ return arr.filter(function(v, i){ return v !== '' && arr.indexOf(v) === i; }).sort(function(a, b){ return String(a).localeCompare(String(b), undefined, {numeric:true}); }); }
function spark(trend){
  if (!trend.length) return '';
  var w = 84, h = 26, n = trend.length;
  var pts = trend.map(function(t, i){ var x = n === 1 ? w/2 : 3 + i*(w-6)/(n-1); var y = h-3 - (t.pct/100)*(h-6); return [x, y]; });
  var line = pts.map(function(p){ return p[0].toFixed(1) + ',' + p[1].toFixed(1); }).join(' ');
  var dots = pts.map(function(p, i){ return '<circle cx="' + p[0].toFixed(1) + '" cy="' + p[1].toFixed(1) + '" r="2.4" fill="' + (trend[i].final ? '#26547C' : '#fff') + '" stroke="#26547C" stroke-width="1.4"><title>Quiz ' + trend[i].n + ': ' + trend[i].pct + '%</title></circle>'; }).join('');
  return '<svg class="spark" width="' + w + '" height="' + h + '" viewBox="0 0 ' + w + ' ' + h + '" aria-label="Scores by quiz"><line x1="0" x2="' + w + '" y1="' + (h-3-0.5*(h-6)) + '" y2="' + (h-3-0.5*(h-6)) + '" stroke="#D9E1E8" stroke-dasharray="2 2"/><polyline points="' + line + '" fill="none" stroke="#26547C" stroke-width="1.6"/>' + dots + '</svg>';
}
function myStu(){ return SID ? { sid: SID, preview: PRM.get('pv') === '1' } : null; }
function call(fn){
  var args = devArgs(fn, [].slice.call(arguments, 1));
  var body = JSON.stringify({ fn: fn, args: args });
  function once(){
    var ctl = window.AbortController ? new AbortController() : null;
    var timer = setTimeout(function(){ if (ctl) ctl.abort(); }, 25000);
    return fetch(API, { method: 'POST', body: body, redirect: 'follow', signal: ctl ? ctl.signal : undefined })
      .then(function(r){ if (!r.ok) throw new Error('SERVER_HTTP_' + r.status); return r.json(); })
      .then(function(j){ if (j.err) throw new Error(j.err); return j.ok; })
      .finally(function(){ clearTimeout(timer); });
  }
  return once().catch(function(e){
    var msg = String(e && e.message || e);
    if (/ALREADY_SUBMITTED|ID_LOCKED|PART1_FIRST|SESSION_EXPIRED|SERVER_HTTP_4/.test(msg)) throw e;
    return new Promise(function(resolve){ setTimeout(resolve, 1200); }).then(once);
  });
}
/* ═════════════════════ NO TRANSLATION ═════════════════════
   The page asks browsers not to translate it. If a translator still changes it (Chrome, Edge, Safari or an extension),
   the page is covered until the student goes back to English, and it is recorded for the instructor. */
var NT = { n: 0, on: false, onHit: null, sentinel: 'Please answer in English.' };
function ntIsTranslated(){
  var h = document.documentElement, b = document.body, s = document.getElementById('ntSent');
  if (/translated-(ltr|rtl)/.test(h.className + ' ' + (b ? b.className : ''))) return true;
  if (h.lang && !/^en/i.test(h.lang)) return true;
  if (s && s.textContent.replace(/\s+/g, ' ').trim() !== NT.sentinel) return true;
  if (document.querySelector('#app font[style*="vertical-align"], #app font[dir="auto"]')) return true;
  return false;
}
function ntCheck(){
  var tr = ntIsTranslated(), ov = document.getElementById('ntOver');
  if (tr && !NT.on){
    NT.on = true; NT.n++;
    if (!ov){ ov = document.createElement('div'); ov.id = 'ntOver'; ov.setAttribute('translate', 'no'); ov.className = 'notranslate';
      ov.style.cssText = 'position:fixed;inset:0;z-index:99999;background:rgba(24,58,87,.97);color:#fff;display:flex;align-items:center;justify-content:center;padding:24px;text-align:center;font:16px/1.6 Poppins,system-ui,Arial,sans-serif';
      ov.innerHTML = '<div style="max-width:440px"><div style="font-size:44px">🚫</div><h2 style="color:#fff;margin:6px 0 10px">Translation is not allowed</h2>' +
        '<p style="margin:0 0 10px">This is an English quiz. Please turn off the translation to continue:</p>' +
        '<p style="margin:0 0 10px;background:rgba(255,255,255,.12);border-radius:10px;padding:10px">Chrome: tap <b>⋮</b> or the translate icon <b>🌐</b> in the address bar → <b>English</b> / <b>Show original</b>.<br>Safari: tap <b>aA</b> → <b>Show Original</b>.</p>' +
        '<p style="margin:0;font-size:13px;opacity:.85">Your answers are kept. Using a translator is recorded for your instructor.</p>' +
        '<p style="margin:12px 0 0;direction:rtl;font-size:15px">الترجمة غير مسموحة. من فضلك أوقف الترجمة وارجع للإنجليزية لتكمل.</p></div>';
      document.body.appendChild(ov); }
    ov.style.display = 'flex';
    if (NT.onHit) try { NT.onHit(NT.n); } catch (e) {}
  } else if (!tr && NT.on){ NT.on = false; if (ov) ov.style.display = 'none'; }
}
function ntStart(){
  if (!document.body || document.getElementById('ntSent')) return;
  var s = document.createElement('span'); s.id = 'ntSent'; s.setAttribute('translate', 'yes'); s.setAttribute('aria-hidden', 'true');
  s.style.cssText = 'position:absolute;left:-9999px;top:0;font-size:12px;white-space:nowrap'; s.textContent = NT.sentinel;
  document.body.appendChild(s);
  setInterval(ntCheck, 800);
  try { new MutationObserver(ntCheck).observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'lang'] }); } catch (e) {}
}
if (typeof VIEW === 'undefined' || VIEW !== 'instructor') ntStart();

/* ═════════════════════ PART 2: LISTENING & SPEAKING ═════════════════════
   Practice only (not in the quiz mark). Uses the browser's own voice (speechSynthesis), speech recognition and Web Audio.
   A short backup recording may be uploaded only when the browser does not recognise enough words; it is used for transcription and then deleted. */
var LS = { leaves: 0, ended: false, active: false, recs: [] };
/* ID lock: this browser's own key, sent with the student's ID (the first phone that uses an ID keeps it). */
var DEV = (function(){ var u = ''; try { u = (typeof PRM !== 'undefined' && PRM.get('dev')) || ''; } catch (e) {} u = String(u).replace(/[^\w-]/g, '').slice(0, 40);
  var d = lstore('dev'); if (u && u !== d){ lstore('dev', u); d = u; }
  if (!d){ d = 'd' + Math.random().toString(36).slice(2, 12) + Date.now().toString(36); lstore('dev', d); } return d; })();
function devFp(){
  var u = navigator.userAgent || '', os = (u.match(/Android [\d.]+(; [^;)]+)?/) || u.match(/iPhone|iPad|Windows NT [\d.]+|Mac OS X|CrOS|Linux/) || [''])[0];
  var br = /Edg\//.test(u) ? 'Edge' : /SamsungBrowser/.test(u) ? 'Samsung Internet' : /OPR\//.test(u) ? 'Opera' : /Firefox|FxiOS/.test(u) ? 'Firefox' : /CriOS|Chrome/.test(u) ? 'Chrome' : /Safari/.test(u) ? 'Safari' : 'Other';
  var tz = ''; try { tz = Intl.DateTimeFormat().resolvedOptions().timeZone || ''; } catch (e) {}
  return [os, br, screen.width + 'x' + screen.height + '@' + (window.devicePixelRatio || 1), (navigator.hardwareConcurrency || '') + 'c', tz].join(' · ');
}
var DEVFN = { getMyFeedback: 1, lookupStudent: 1, getCatalog: 3, getQuiz: 4, getMyResult: 2, getMyResults: 2, getFixQuiz: 3, getListenSpeak: 2, getMySpeaking: 2, getFeedbackForm: 1 };
/* A browser where an instructor signed in (the last 12 hours): student pages there are previews. */
function isStaff(){ var v = Number(lstore('staff')); return v > 0 && Date.now() - v < 12 * 3600000; }
function devArgs(fn, args){
  var me = null; try { me = typeof myStu === 'function' ? myStu() : null; } catch (e) {}
  if ((me && me.preview) || isStaff()){ if (fn === 'getQuiz' && state.qcode){ while (args.length < 6) args.push(''); args.push(state.qcode); } return args; }  // instructor preview, or a browser where staff signed in: no lock
  if (DEVFN[fn] !== undefined){ while (args.length < DEVFN[fn]) args.push(''); args.push(DEV, devFp()); }
  if (fn === 'getQuiz' && state.qcode){ while (args.length < 6) args.push(''); args.push(state.qcode); }
  else if ((fn === 'submitQuiz' || fn === 'submitListenSpeak' || fn === 'submitFeedback') && args[0]){ args[0].dev = DEV; args[0].fp = devFp(); }
  return args;
}
function lsSR(){ return window.SpeechRecognition || window.webkitSpeechRecognition || null; }
/* Phones (Android, iPhone): speech recognition needs the microphone to itself, so the voice meter is not used there. */
var LS_AND = /Android/i.test(navigator.userAgent), LS_MOB = LS_AND || /iPhone|iPad|iPod/i.test(navigator.userAgent) || (/Macintosh/.test(navigator.userAgent) && navigator.maxTouchPoints > 1);
function lsFreeMic(stream){ try { stream && stream.getTracks().forEach(function(t){ t.stop(); }); } catch (e) {} }
function lsBrowser(){ var u = navigator.userAgent;
  return (/iPhone|iPad/.test(u) ? 'iPhone/iPad' : /Android/.test(u) ? 'Android' : /Mac/.test(u) ? 'Mac' : /Windows/.test(u) ? 'Windows' : 'Other') + ' · ' +
    (/EdgA?\//.test(u) ? 'Edge' : /SamsungBrowser/.test(u) ? 'Samsung Internet' : /Firefox|FxiOS/.test(u) ? 'Firefox' : /CriOS/.test(u) ? 'Chrome (iOS)' : /Chrome\//.test(u) ? 'Chrome' : /Safari\//.test(u) ? 'Safari' : 'Other'); }
function lsMicHelp(){
  var u = navigator.userAgent, ios = /iPhone|iPad/.test(u), and = /Android/.test(u);
  return '<div class="lshelpbox"><b>How to allow the microphone</b>' +
    (ios ? '<ol><li>iPhone <b>Settings → General → Keyboard</b>: turn on <b>Enable Dictation</b> (Safari needs it to turn speech into text).</li>' +
      '<li><b>Settings → Safari → Microphone</b>: choose <b>Ask</b> or <b>Allow</b>.</li>' +
      '<li>In Safari, tap <b>aA</b> (or the page icon) next to the address → <b>Website Settings → Microphone → Allow</b>.</li>' +
      '<li>Close this tab, open the quiz link again and press <b>Allow</b>. Use Safari, not the Instagram, Facebook or WhatsApp browser.</li></ol>'
    : and ? '<ol><li>Use <b>Chrome</b> (not the Facebook, Instagram or WhatsApp browser, and not Samsung Internet).</li><li>Tap the icon at the left of the address → <b>Permissions → Microphone → Allow</b>.</li>' +
      '<li>Phone <b>Settings → Apps → Chrome → Permissions → Microphone → Allow</b>.</li><li>Reload the page and press <b>Allow</b>.</li></ol>'
    : '<ol><li>Use <b>Chrome</b> or <b>Edge</b> (or Safari on a Mac).</li><li>Click the icon at the left of the address bar → <b>Microphone → Allow</b>, then reload the page.</li><li>Check that a microphone is connected and not used by another app (Zoom, Teams…).</li></ol>') + '</div>';
}
function lsLink(key){
  var me = (typeof myStu === 'function' && myStu()) || {};
  if (SPEAKPAGE && me.sid) return SPEAKPAGE + (SPEAKPAGE.indexOf('?') > -1 ? '&' : '?') + 'quiz=' + encodeURIComponent(key) + '&sid=' + encodeURIComponent(me.sid) + (me.preview ? '&pv=1' : '&dev=' + encodeURIComponent(DEV)) + '&api=' + encodeURIComponent(BASE);
  return BASE + '?quiz=' + encodeURIComponent(key) + '&part=ls';
}

/* ── voices ── */
function lsVoices(){
  if (!window.speechSynthesis) return [];
  var all = speechSynthesis.getVoices().filter(function(v){ return /^en[-_]/i.test(v.lang); });
  var local = all.filter(function(v){ return v.localService; }); if (local.length) all = local;   // online voices often stay silent on phones
  all.sort(function(a, b){ var s = function(v){ return (/en[-_](GB|US)/i.test(v.lang) ? 0 : 1) + (v.localService ? 0 : 0.5); }; return s(a) - s(b); });
  return all;
}
function lsSay(text, opt){
  opt = opt || {};
  return new Promise(function(res){
    if (!window.speechSynthesis){ res(); return; }
    var u = new SpeechSynthesisUtterance(text), vs = lsVoices();
    u.lang = 'en-US'; u.rate = opt.rate || 0.9; u.pitch = opt.pitch || 1;
    if (opt.voice !== undefined && vs.length) u.voice = vs[opt.voice % vs.length];
    var done = false, began = false, ka = null, fin = function(){ if (!done){ done = true; clearInterval(ka); res(); } };
    u.onstart = function(){ began = true; LS.soundOk = true; };
    u.onend = fin; u.onerror = function(){ LS.soundFail = (LS.soundFail || 0) + 1; fin(); };
    ka = setInterval(function(){ try { if (speechSynthesis.paused) speechSynthesis.resume(); } catch (e) {} }, 1000);   // Chrome sometimes pauses by itself
    setTimeout(function(){ if (!began && !speechSynthesis.speaking){ LS.soundFail = (LS.soundFail || 0) + 1; fin(); } }, 3000);   // the voice never started
    setTimeout(fin, 4000 + text.length * 120);   // some phones never fire "end"
    try { if (speechSynthesis.paused) speechSynthesis.resume(); } catch (e) {}
    speechSynthesis.speak(u);
  });
}
function lsPlayLines(lines, slow){
  var vs = lsVoices(), who = {}, n = 0;
  lines.forEach(function(l){ if (who[l[0]] === undefined) who[l[0]] = n++; });
  var pitch = [1, 1.2, 0.85], chain = Promise.resolve();
  if (window.speechSynthesis) speechSynthesis.cancel();
  lines.forEach(function(l){
    var i = who[l[0]], sameVoice = vs.length < 2;
    chain = chain.then(function(){ return lsSay(l[1], { voice: i, pitch: sameVoice ? pitch[i % 3] : 1, rate: slow ? 0.82 : 0.9 }); })
      .then(function(){ return new Promise(function(r){ setTimeout(r, 350); }); });
  });
  return chain;
}
function lsListenBtn(word){ return '<button type="button" class="lsword" data-say="' + esc(word) + '">🔊 ' + esc(word) + '</button>'; }
function lsWireSay(root){ (root || app).querySelectorAll('[data-say]').forEach(function(b){ b.onclick = function(){ if (window.speechSynthesis) speechSynthesis.cancel(); lsSay(b.dataset.say, { rate: 0.75 }); }; }); }

/* ── recorder: speech recognition + (when allowed) a voice-level meter for pauses ── */
function LsRec(stream, meterEl, opts){
  // opts.audioOnly: no browser recognition, only a recording (turned into text on the server).
  // opts.record: also keep a recording (sent only if the browser catches few words).
  opts = opts || {};
  var SR = opts.audioOnly ? null : lsSR(), self = this, finals = [], interim = '', rec = null, stopped = false, t0 = 0, firstV = 0, lastV = 0, silentFrom = 0;
  self.pauses = 0; self.longest = 0; self.voiced = 0; self.audio = false; self.error = ''; self.errs = []; self.results = 0; self.restarts = 0; self.freed = false;
  var ctx = null, an = null, timer = null, floor = 0.01, calib = [], mr = null, chunks = [], mime = '';
  function startMeter(){
    if (!stream) return;
    try {
      ctx = new (window.AudioContext || window.webkitAudioContext)(); var src = ctx.createMediaStreamSource(stream);
      an = ctx.createAnalyser(); an.fftSize = 1024; src.connect(an); self.audio = true;
      var buf = new Uint8Array(an.fftSize);
      timer = setInterval(function(){
        an.getByteTimeDomainData(buf); var s = 0; for (var i = 0; i < buf.length; i++){ var v = (buf[i] - 128) / 128; s += v * v; }
        var rms = Math.sqrt(s / buf.length), now = Date.now();
        if (meterEl) meterEl.style.width = Math.min(100, Math.round(rms * 400)) + '%';
        if (now - t0 < 600){ calib.push(rms); floor = Math.max(0.012, Math.min(0.06, calib.reduce(function(a, b){ return a + b; }, 0) / calib.length * 2.2)); return; }
        if (rms > floor){
          self.voiced += 0.1;
          if (!firstV) firstV = now;
          if (silentFrom && lastV){ var gap = (now - silentFrom) / 1000; if (gap > 2){ self.pauses++; self.longest = Math.max(self.longest, gap); } }
          silentFrom = 0; lastV = now;
        } else if (!silentFrom) silentFrom = now;
      }, 100);
    } catch (e) { self.audio = false; }
  }
  function stopMeter(){ try { clearInterval(timer); } catch (e) {} try { ctx && ctx.close(); } catch (e) {} }
  function startRecorder(){
    if (!stream || !(opts.record || opts.audioOnly) || !window.MediaRecorder) return;
    var types = ['audio/webm;codecs=opus', 'audio/webm', 'audio/mp4', 'audio/ogg;codecs=opus', ''];
    for (var i = 0; i < types.length; i++){ if (!types[i] || (MediaRecorder.isTypeSupported && MediaRecorder.isTypeSupported(types[i]))){ mime = types[i]; break; } }
    try { mr = new MediaRecorder(stream, mime ? { mimeType: mime, audioBitsPerSecond: 24000 } : { audioBitsPerSecond: 24000 }); }
    catch (e) { try { mr = new MediaRecorder(stream); } catch (x) { mr = null; return; } }
    mr.ondataavailable = function(e){ if (e.data && e.data.size) chunks.push(e.data); };
    try { mr.start(1000); self.recording = true; } catch (e) { mr = null; }
  }
  function stopRecorder(){
    return new Promise(function(res){
      if (!mr) return res(null);
      var done = function(){
        if (!chunks.length) return res(null);
        var type = (mr && mr.mimeType) || mime || 'audio/webm', blob = new Blob(chunks, { type: type }), fr = new FileReader();
        if (blob.size < 2000) return res(null);                       // an empty or broken recording is never sent
        fr.onloadend = function(){ var s = String(fr.result || ''); res({ b64: s.slice(s.indexOf(',') + 1), mime: type.split(';')[0], secs: Math.round((Date.now() - t0) / 1000), size: blob.size }); };
        fr.onerror = function(){ res(null); };
        fr.readAsDataURL(blob);
      };
      try { mr.onstop = done; if (mr.state !== 'inactive') mr.stop(); else done(); } catch (e) { done(); }
      setTimeout(function(){ res(null); }, 6000);
    });
  }
  var lastResAt = 0;
  function listen(){
    if (!SR) return;
    rec = new SR(); rec.lang = 'en-US'; rec.continuous = !LS_AND; rec.interimResults = true;   // Android: one phrase per session, restarted (avoids repeated words)
    var mine = [];
    rec.onresult = function(ev){
      interim = '';
      for (var i = ev.resultIndex; i < ev.results.length; i++){
        var tx = ev.results[i][0].transcript;
        if (ev.results[i].isFinal){
          var last = mine.length ? mine[mine.length - 1] : null;
          if (last !== null && tx.toLowerCase().trim().indexOf(finals[last].toLowerCase().trim()) === 0) finals[last] = tx;   // Android repeats the phrase so far
          else { finals.push(tx); mine.push(finals.length - 1); }
        } else interim += tx;
      }
      var now = Date.now();
      if (!self.audio){                         // no meter: estimate pauses from when words arrive
        if (!firstV) firstV = now;
        if (lastResAt){ var gap = (now - lastResAt) / 1000; if (gap > 2.5){ self.pauses++; self.longest = Math.max(self.longest, gap - 0.5); } }
        lastV = now; self.voiced = (lastV - firstV) / 1000;
      }
      lastResAt = now; self.results++;
      if (self.onText) self.onText(self.text());
    };
    rec.onerror = function(e){
      self.error = e.error || 'error'; if (self.errs.indexOf(self.error) < 0) self.errs.push(self.error);
      if (e.error === 'audio-capture' && stream && !self.recording){ stopMeter(); self.audio = false; try { stream.getTracks().forEach(function(t){ t.stop(); }); } catch (x) {} stream = null; }
      if (e.error === 'not-allowed' || e.error === 'service-not-allowed'){ stopped = true; if (self.onFail) self.onFail(e.error); }
    };
    rec.onend = function(){ if (!stopped && self.restarts < 12){ self.restarts++; try { listen(); } catch (x) { self.errs.push('restart'); } } else if (!stopped && self.onFail) { self.onFail('recognition-stopped'); } };
    try { rec.start(); } catch (x) { self.errs.push('start'); if (self.onFail) self.onFail('recognition-start'); }
  }
  self.text = function(){ return (finals.join(' ') + ' ' + interim).replace(/\s+/g, ' ').trim(); };
  self.start = function(){
    t0 = Date.now(); startMeter(); startRecorder(); listen();
    if (meterEl && !stream && meterEl.parentNode) meterEl.parentNode.style.display = 'none';
    // Safety (no recording): the meter hears a voice but no words arrive → give the microphone to speech recognition only.
    if (!self.recording) setTimeout(function(){
      if (stopped || lastResAt || !self.audio || self.voiced < 2) return;
      stopMeter(); self.audio = false; lsFreeMic(stream); stream = null; self.freed = true; self.audioWas = true;
      if (meterEl && meterEl.parentNode) meterEl.parentNode.style.display = 'none';
      try { rec && rec.abort(); } catch (e) {}
    }, 6000);
  };
  self.stop = function(){
    stopped = true; try { rec && rec.stop(); } catch (e) {}
    return new Promise(function(res){ setTimeout(function(){
      stopMeter(); try { rec && rec.abort(); } catch (e) {}
      stopRecorder().then(function(audio){
        var end = Date.now(), span = firstV ? ((lastV || end) - firstV) / 1000 : 0;
        res({ text: self.text(), audio: audio, m: { secs: Math.round(span), pauses: self.pauses, longest: Math.round(self.longest * 10) / 10, voiced: Math.round(self.voiced), audio: self.audio, total: Math.round((end - t0) / 1000),
          errs: self.errs.slice(0, 6), results: self.results, restarts: self.restarts, freed: !!self.freed, rec: !!audio, audioOnly: !!opts.audioOnly } });
      });
    }, 1300); });
  };
}

/* ── the page ── */
function lsView(){
  var me0 = myStu(); if (SPEAKPAGE && me0 && me0.sid && !window.LS_EXTERNAL){ app.innerHTML = '<p class="loading">Opening the speaking page…</p>'; window.top.location.href = lsLink(QUIZKEY); return; }
  var pt = document.getElementById('pageTitle'); if (pt) pt.textContent = 'Listening & Speaking';
  document.getElementById('foot').innerHTML = '<span>Recordings are only used to turn your speech into text, then deleted.</span><a href="' + BASE + '">Back to quizzes</a>';
  var me = myStu();
  if (!me){ app.innerHTML = '<div class="none"><strong>Please write your Student ID on the home page first.</strong><br><a href="' + BASE + '">Go to the home page</a></div>'; return; }
  app.innerHTML = '<p class="loading">Loading…</p>';
  call('getListenSpeak', QUIZKEY, me.sid).then(function(t){
    if (t.done) return lsLoadReview(me.sid, false);
    state.ls = t; t.me = me; lsIntro(t);
  }).catch(function(e){
    var m = errMsg(e);
    if (m.indexOf('PART1_FIRST') > -1) app.innerHTML = '<div class="none"><strong>Please do Part 1 of this quiz first.</strong><br>Part 2 (listening and speaking) opens after you submit Part 1. <a href="' + BASE + '?quiz=' + encodeURIComponent(QUIZKEY) + '">Open Part 1</a></div>';
    else app.innerHTML = '<div class="err">' + esc(m) + '</div><button class="btn" onclick="location.reload()">Try again</button>';
  });
}
function lsLoadReview(sid, aiNow){
  app.innerHTML = '<p class="loading">Loading your result…</p>';
  call('getMySpeaking', QUIZKEY, sid).then(function(r){ lsRenderReview(r, aiNow, sid); }).catch(function(e){ app.innerHTML = '<div class="err">' + esc(errMsg(e)) + '</div><button class="btn" onclick="location.reload()">Try again</button>'; });
}
/* Shown when the browser cannot read the listening aloud: lets the student copy this page's link into Safari or Chrome. */
function lsCopyLink(){
  var b = document.getElementById('lsLinkBox'), url = location.href, ok = false;
  try { if (navigator.clipboard && navigator.clipboard.writeText) { navigator.clipboard.writeText(url); ok = true; } } catch (e) {}
  if (!ok && b) { try { b.focus(); b.select(); b.setSelectionRange(0, 99999); ok = document.execCommand('copy'); } catch (e) {} }
  try { toast(ok ? 'Link copied. Paste it into Safari or Chrome.' : 'Press and hold the link, choose Copy, then paste it into Safari or Chrome.'); } catch (e) {}
}
/* 15 Dec 2026: iPhone Chrome / app browsers and Firefox fail the speaking part far more often. Warn before the student starts. */
function lsBrowserWarn(){
  var u = navigator.userAgent || '', ios = /iPhone|iPad|iPod/.test(u) || (/Macintosh/.test(u) && navigator.maxTouchPoints > 1);
  if (ios && (/CriOS|FxiOS|EdgiOS|OPiOS|GSA\//.test(u) || /FBAN|FBAV|Instagram|Line\/|Snapchat|TikTok|Twitter|WhatsApp/i.test(u)))
    return '<div class="err"><b>iPhone: please open this page in Safari.</b> The speaking part often does not work in Chrome or in app browsers on iPhone (the microphone hears you but no words are caught). Copy the link, open <b>Safari</b>, paste it and continue.<div style="margin-top:8px"><input readonly id="lsLinkBox" value="' + esc(location.href) + '" style="width:100%" onclick="this.select()"><button class="btn" style="margin-top:6px" onclick="lsCopyLink()">Copy link</button></div><p style="margin:10px 0 0;direction:rtl">على الأيفون افتح اللينك من متصفح <b>Safari</b> مش Chrome عشان المايك يشتغل. انسخ اللينك وافتحه في Safari.</p></div>';
  if (!ios && /Firefox/.test(u))
    return '<div class="notice"><b>Please use Chrome or Edge for the speaking part.</b> Firefox cannot turn speech into text, so your voice is recorded instead and this often fails.</div>';
  return '';
}
function lsIntro(t){
  var SR = lsSR(), tts = !!window.speechSynthesis, nB = t.speak.length;
  app.innerHTML = '<div class="paper"><h2 style="margin-top:0">Part 2: Listening &amp; Speaking — ' + esc(t.name) + '</h2>' +
    (t.retake ? '<div class="err"><b>Speaking retake.</b> ' + (t.retake === 'instructor' ? 'Your instructor asked you to do the speaking again.' : 'Last time the browser did not hear your words, so your speaking could not be marked.') + ' Please do the speaking again. Your listening mark is kept.</div>' : '') +
    (t.counts ? '<p><b>Part 2 is part of your quiz mark: Listening 5 points + Speaking 5 points.</b> Your instructor sees your progress every week. It takes about 6 minutes.</p>'
      : '<p>This is <b>practice for your speaking and listening</b>. It does <b>not</b> change the mark of this test, but your instructor sees your progress. It takes about ' + (t.mock ? 10 : 6) + ' minutes.</p>') +
    '<ol class="lsplan">' + (t.speakingOnly ? '' : '<li><b>🎧 Listening</b>: listen (2 times), answer 4 questions and write one sentence.</li>') +
    '<li><b>🎤 Read aloud</b>: read ' + t.read.length + ' sentences once (pronunciation).</li>' +
    '<li><b>🎤 Speak</b>: answer ' + (nB > 1 ? nB + ' questions' : 'one question') + ' (' + t.speak.map(function(s){ return s.secs + ' seconds'; }).join(' and ') + '). You speak once: no pause and no second try.</li></ol>' +
    '<div class="notice">Find a quiet place. Headphones help. <b>Stay on this page while you speak</b>: if you leave the page twice, the speaking part ends.</div>' +
    lsBrowserWarn() + (!tts ? '<div class="err">This browser cannot read the listening aloud. <b>Copy this link and open it in Safari (iPhone) or Chrome (Android).</b> Links opened inside WhatsApp, Instagram or any app with its own built-in browser often do not work.<div style="margin-top:8px"><input readonly id="lsLinkBox" value="' + esc(location.href) + '" style="width:100%" onclick="this.select()"><button class="btn" style="margin-top:6px" onclick="lsCopyLink()">Copy link</button></div></div>' : '') +
    (!SR ? (window.MediaRecorder ? '<div class="notice">This browser can\'t turn speech into text, so your voice will be <b>recorded</b> and turned into text by the website. For the best result use <b>Chrome</b> (Android or laptop) or <b>Safari</b> (iPhone).</div>'
      : '<div class="err">Please open this quiz in Chrome or Safari to do the speaking part.' + (t.speakingOnly ? '' : ' You can do the listening now and the speaking later in Chrome or Safari.') + '</div>') : '') +
    '<button class="btn red" id="lsgo"' + (!tts && !t.speakingOnly ? ' disabled' : '') + '>' + (t.speakingOnly ? 'Start speaking' : 'Start listening') + '</button></div>';
  document.getElementById('lsgo').onclick = function(){
    if (window.speechSynthesis){ try { speechSynthesis.speak(new SpeechSynthesisUtterance(' ')); } catch (e) {} }   // unlocks the voice on iPhone
    if (t.speakingOnly) lsSpeakStart(t, null); else lsListening(t);
  };
}
function lsListening(t){
  LS.translated = LS.translated || 0; NT.onHit = function(){ LS.translated++; };
  var L = t.listen, plays = 2, dplays = 2, playing = false;
  app.innerHTML = '<div class="paper"><div class="secbar" style="margin-top:-26px;border-radius:12px 12px 0 0">🎧 Listening: ' + esc(L.title) + '</div>' +
    '<p>Press play and listen. You can listen <b>2 times</b>. Then answer the questions.</p>' +
    '<p class="muted" style="font-size:13px;margin:0 0 8px">🔊 Turn the volume up. iPhone: switch off silent mode (the switch on the side). Bluetooth headphones: connect them before you press play.</p>' +
    '<button class="btn" id="lsplay">▶ Play the recording (2 left)</button> <span id="lsnow" class="muted"></span>' +
    '<div id="lsnosnd" style="margin-top:8px"><a href="#" id="lsnoshow" style="font-size:13px">🔇 I can\'t hear anything</a></div>' +
    L.qs.map(function(x, i){ return '<div class="qitem" id="lq' + i + '"><div class="qt">' + (i + 1) + '. ' + esc(x.q) + '</div>' + x.options.map(function(o, j){
      return '<label class="opt"><input type="radio" name="lq' + i + '" value="' + j + '"><span>' + 'abc'.charAt(j) + '. ' + esc(o) + '</span></label>'; }).join('') + '</div>'; }).join('') +
    '<div class="qitem" id="ldict"><div class="qt">5. Dictation: listen and write the sentence.</div><button class="btn small ghost" id="lsdplay">▶ Play the sentence (2 left)</button>' +
    '<input id="lsdict" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="Write what you hear…" style="margin-top:8px"></div>' +
    '<button class="btn red" id="lsnext">Next: Speaking</button></div>';
  var pb = document.getElementById('lsplay'), db = document.getElementById('lsdplay'), noSound = false;
  var showText = function(auto){
    var box = document.getElementById('lsnosnd'); if (!box || noSound) return;
    box.innerHTML = '<div class="err" style="margin:0"><b>' + (auto ? 'Your phone did not play the sound.' : 'No sound?') + '</b> Turn the volume up (iPhone: silent mode off) and press play again. If it still does not work, read the text instead.' +
      '<br><button class="btn small" id="lstext" style="margin-top:8px">Show the text instead</button></div>';
    document.getElementById('lstext').onclick = function(){ noSound = true; if (window.speechSynthesis) speechSynthesis.cancel();
      box.innerHTML = '<div class="aibox"><b>' + esc(L.title) + '</b><br>' + L.lines.map(function(l){ return '<b>' + esc(l[0]) + ':</b> ' + esc(l[1]); }).join('<br>') + '</div>' +
        '<p class="muted" style="font-size:13px">Dictation (number 5): write this sentence: <b>' + esc(L.dict) + '</b></p>'; };
  };
  document.getElementById('lsnoshow').onclick = function(e){ e.preventDefault(); showText(false); };
  pb.onclick = function(){
    if (playing || plays <= 0) return; playing = true; plays--; pb.disabled = true; document.getElementById('lsnow').textContent = 'Playing…';
    lsPlayLines(L.lines, /STR|BG1/.test(t.level)).then(function(){ if (!LS.soundOk){ plays++; showText(true); } playing = false; pb.disabled = plays <= 0 && LS.soundOk; pb.textContent = plays > 0 ? '▶ Play again (1 left)' : 'No more plays'; document.getElementById('lsnow').textContent = ''; });
  };
  db.onclick = function(){
    if (playing || dplays <= 0) return; playing = true; dplays--; db.disabled = true;
    lsSay(L.dict, { rate: 0.75, voice: 0 }).then(function(){ playing = false; db.disabled = dplays <= 0; db.textContent = dplays > 0 ? '▶ Play again (1 left)' : 'No more plays'; });
  };
  app.querySelectorAll('.opt input').forEach(function(x){ x.onchange = function(){ app.querySelectorAll('.opt').forEach(function(l){ l.classList.toggle('sel', l.querySelector('input').checked); }); }; });
  document.getElementById('lsnext').onclick = function(){
    var ans = L.qs.map(function(x, i){ var c = app.querySelector('input[name="lq' + i + '"]:checked'); return c ? Number(c.value) : null; });
    var miss = ans.filter(function(a){ return a === null; }).length + (document.getElementById('lsdict').value.trim() ? 0 : 1);
    var go = function(){ if (window.speechSynthesis) speechSynthesis.cancel(); lsSpeakStart(t, { ans: ans, dict: document.getElementById('lsdict').value.trim(), plays: 2 - plays, noSound: noSound || (!LS.soundOk && !!LS.soundFail) }); };
    if (miss) modal('<h3>Some answers are empty</h3><p>You cannot come back to the listening. Go on to speaking?</p>', 'Yes, go on', go); else go();
  };
}
function lsSpeakStart(t, listen){
  var SR = lsSR(), canRec = !!(window.MediaRecorder && navigator.mediaDevices && navigator.mediaDevices.getUserMedia);
  var listenOnly = function(why){
    if (LS.onVis) document.removeEventListener('visibilitychange', LS.onVis); LS.active = false;
    app.innerHTML = '<div class="paper"><h2 style="margin-top:0">🎤 Speaking</h2><div class="err">' + why + '</div>' + lsMicHelp() +
      '<p>' + (listen ? 'You can send your listening answers now and do the speaking later from this page in Chrome or Safari.' : 'Please try again in Chrome or Safari.') + '</p>' +
      (SPEAKPAGE && !window.LS_EXTERNAL ? '<a class="btn red" href="' + lsLink(t.key) + '">Open the speaking page</a> ' : '') +
      (listen ? '<button class="btn ' + (SPEAKPAGE && !window.LS_EXTERNAL ? 'ghost' : 'red') + '" id="lsonly">Send my listening answers</button>' : '') + '</div>';
    var b = document.getElementById('lsonly'); if (b) b.onclick = function(){ lsSubmit(t, listen, null, null, false, why); };
  };
  if (!SR && !canRec) return listenOnly('Please open this quiz in Chrome or Safari to do the speaking part.');
  LS.audioMode = !SR;                                   // no speech recognition in this browser: record the voice instead
  app.innerHTML = '<div class="paper"><h2 style="margin-top:0">🎤 Speaking</h2><p>Your browser will ask to use the microphone. Press <b>Allow</b>.</p>' +
    '<p class="muted">The browser turns your speech into text. A backup recording is also prepared in case the browser misses your words; it is sent for transcription and then deleted.</p><button class="btn red" id="lsmic">Turn on the microphone</button></div>';
  document.getElementById('lsmic').onclick = function(){
    LS.diag = null; LS.mode = LS.audioMode ? 'recording' : 'browser';
    try { navigator.permissions.query({ name: 'microphone' }).then(function(s){ LS.perm = s.state; }).catch(function(){}); } catch (e) {}
    var b = this; b.disabled = true; b.textContent = 'Waiting for the microphone…';
    var go = function(stream){
      if (stream && LS_MOB && !LS.audioMode){ lsFreeMic(stream); stream = null; }       // phones: recognition needs the microphone to itself
      LS.stream = stream;
      LS.onMicFail = function(err){ lsToAudioMode().then(function(){ toast('The browser could not hear you. Your voice is now recorded instead.'); }).catch(function(){ listenOnly('The browser could not turn your speech into text (' + esc(err) + ').'); }); };
      lsGuard(t, listen); lsMicCheck(t, function(){ lsReadAloud(t, listen); }, function(){ listenOnly('We could not confirm that your microphone works, so the speaking has to wait. Try again on a phone or laptop with Chrome or Safari.'); });
    };
    if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia)
      navigator.mediaDevices.getUserMedia({ audio: true }).then(go).catch(function(e){
        LS.micErr = (e && e.name) || 'error';
        listenOnly('The microphone is blocked (' + esc(LS.micErr) + '). Allow the microphone for this site, or open the quiz in Chrome or Safari.'); });
    else go(null);
  };
}
/* Switch to "recording" mode: the voice is recorded and turned into text on the website. */
function lsToAudioMode(){
  LS.audioMode = true; LS.mode = 'recording';
  if (LS.stream && LS.stream.getTracks().some(function(x){ return x.readyState === 'live'; })) return Promise.resolve(LS.stream);
  return navigator.mediaDevices.getUserMedia({ audio: true }).then(function(s){ LS.stream = s; return s; });
}
/* Microphone check before the speaking: "Hello, my name is …" */
function lsMicCheck(t, next, later){
  var attempt = 0;
  var run = function(){
    attempt++;
    lsStage('🎤 Microphone check', '<p>When you press <b>Start</b>, say: <b>"Hello, my name is …"</b> (your name).</p>' +
      '<div class="lsheard" id="mcHeard"><i>' + (LS.audioMode ? 'Recording…' : '…') + '</i></div><div class="meter" id="mcMeterBox"><div id="mcLvl"></div></div>' +
      '<button class="btn red" id="mcGo">Start</button>');
    document.getElementById('mcGo').onclick = function(){
      var b = this; b.disabled = true; b.textContent = 'Listening… say "Hello, my name is …"';
      var r = new LsRec(LS.audioMode ? LS.stream : LS.stream, document.getElementById('mcLvl'), { audioOnly: LS.audioMode, record: true });
      var ended = false, end = function(){ if (ended) return; ended = true; r.stop().then(function(x){
        var words = String(x.text || '').split(/\s+/).filter(Boolean).length, heard = LS.audioMode ? (!x.m.audio ? !!x.audio : x.m.voiced >= 1) : words >= 2;
        LS.check = { mode: LS.mode, words: words, voiced: x.m.voiced, ok: heard, tries: attempt };
        if (heard){ lsStage('🎤 Microphone check', '<div class="notice" style="margin-top:0">✅ <b>We can hear you.</b>' + (words ? ' The browser heard: "' + esc(x.text) + '"' : '') + '</div><button class="btn red" id="mcNext">Start the speaking</button>');
          document.getElementById('mcNext').onclick = next; return; }
        lsStage('🎤 Microphone check', '<div class="err" style="margin-top:0"><b>We couldn\'t hear you.</b></div>' +
          '<ul class="lshelp"><li>Speak a little louder, close to the phone, in a quiet place.</li><li>Use <b>Chrome</b> (Android or laptop) or <b>Safari</b> (iPhone). Samsung Internet and app browsers (WhatsApp, Facebook) often don\'t work.</li><li>If the browser asks for the microphone, press <b>Allow</b>.</li></ul>' +
          '<button class="btn red" id="mcAgain">Try again</button> ' + (LS.audioMode ? '' : '<button class="btn ghost" id="mcRec">Record my voice instead</button> ') + (attempt >= 2 && later ? '<button class="btn ghost" id="mcLater">Do the speaking later</button>' : '') + '<p class="muted" style="margin-top:8px">You can start the speaking only when we can hear you.</p>');
        document.getElementById('mcAgain').onclick = run;
        var rb = document.getElementById('mcRec'); if (rb) rb.onclick = function(){ lsToAudioMode().then(run).catch(function(){ toast('The microphone is blocked. Allow it and try again.'); }); };
        var lb = document.getElementById('mcLater'); if (lb) lb.onclick = later;
      }); };
      r.onText = function(x){ document.getElementById('mcHeard').textContent = x; if (x.split(/\s+/).filter(Boolean).length >= 4) setTimeout(end, 600); };
      r.start(); setTimeout(end, 6000);
    };
  };
  run();
}
/* Leaving the page while speaking: first time a warning, second time the speaking part ends. */
function lsGuard(t, listen){
  LS.leaves = 0; LS.ended = false; LS.active = true;
  if (LS.onVis) document.removeEventListener('visibilitychange', LS.onVis);
  LS.onVis = function(){
    if (!LS.active || document.hidden) { if (LS.active && document.hidden) LS.leaves++; return; }
    if (LS.leaves === 1) modal('<h3>⚠ You left the page</h3><p>Please stay on this page while you speak. This is recorded. <b>If you leave again, the speaking part will end.</b></p>', 'OK, continue', function(){});
    else if (LS.leaves >= 2 && !LS.ended){ LS.ended = true; if (LS.finishNow) LS.finishNow(); }
  };
  document.addEventListener('visibilitychange', LS.onVis);
}
function lsCountdown(el, secs, onEnd){
  var end = Date.now() + secs * 1000, h = setInterval(function(){
    var left = Math.max(0, Math.ceil((end - Date.now()) / 1000)); el.textContent = left;
    if (!left){ clearInterval(h); onEnd(); }
  }, 200);
  el.textContent = secs; return function(){ clearInterval(h); };
}
function lsStage(title, bodyHtml){
  app.innerHTML = '<div class="paper lsstage"><div class="secbar" style="margin-top:-26px;border-radius:12px 12px 0 0">' + title + '</div>' + bodyHtml + '</div>';
}
function lsRecordStep(opt){
  // opt: { title, body, prep, secs, minSecs, onDone(result) }
  var audioMode = !!LS.audioMode;
  lsStage(opt.title, opt.body + '<div class="lsclock"><span id="lsphase">Get ready</span>: <b id="lscd">' + opt.prep + '</b> s</div>' +
    '<div id="lsrecbox" style="display:none"><div class="lsrec"><span class="dot"></span> Recording — speak now</div><div class="meter"><div id="lslvl"></div></div>' +
    '<div class="lsheard" id="lsheard"><i>' + (audioMode ? 'Your voice is recorded. It is turned into text after you finish.' : '…') + '</i></div><button class="btn ghost" id="lsfin" disabled>I have finished</button></div>' +
    '<button class="btn small ghost" id="lsskip">I\'m ready, start now</button>');
  var cd = document.getElementById('lscd'), started = false, rec, stopCd = null, finished = false;
  var finish = function(){
    if (finished) return; finished = true; if (stopCd) stopCd();
    document.getElementById('lsfin').disabled = true; document.getElementById('lsphase').textContent = 'Saving';
    (rec ? rec.stop() : Promise.resolve({ text: '', m: {} })).then(function(r){
      LS.finishNow = null; lsNote(r, opt.tries || 0);
      var noWords = !String(r.text || '').trim(), silent = audioMode ? (!r.m.audio ? !(r.audio && r.audio.secs >= 3) : !(r.m.voiced >= 1)) : noWords;
      if (silent && !(audioMode && !r.m.audio) && (opt.tries || 0) < 2 && !LS.ended){
        lsStage(opt.title, '<div class="err" style="margin-top:0"><b>🎤 We couldn\'t hear you.</b> ' + (audioMode ? 'The recording is silent.' : 'The browser did not catch any words.') + '</div>' +
          '<ul class="lshelp"><li>Hold the phone close and speak clearly, a little louder.</li><li>Find a quiet place, and check the internet.</li><li>If the browser asks for the microphone, press <b>Allow</b>.</li>' +
          (audioMode ? '' : '<li>Press <b>Record again</b>: this time your voice is recorded and turned into text by the website.</li>') + '</ul>' +
          '<button class="btn red" id="lsagain">🎤 Record again</button> <button class="btn ghost" id="lsgoon">Continue without it</button>');
        document.getElementById('lsagain').onclick = function(){
          var again = function(){ lsRecordStep(Object.assign({}, opt, { tries: (opt.tries || 0) + 1, prep: 3 })); };
          if (audioMode || !window.MediaRecorder) again(); else lsToAudioMode().then(again).catch(again);
        };
        document.getElementById('lsgoon').onclick = function(){ opt.onDone(r); };
        return;
      }
      opt.onDone(r);
    });
  };
  var startRec = function(){
    if (started) return; started = true; if (stopCd) stopCd();
    document.getElementById('lsskip').style.display = 'none'; document.getElementById('lsrecbox').style.display = 'block';
    document.getElementById('lsphase').textContent = 'Time left';
    var stream = LS.stream;
    rec = new LsRec(stream, document.getElementById('lslvl'), { audioOnly: audioMode, record: true });
    rec.onFail = function(err){ if (!rec.text() && LS.onMicFail && !LS.spoke){ finished = true; if (stopCd) stopCd(); LS.finishNow = null; LS.onMicFail(err);
        setTimeout(function(){ lsRecordStep(Object.assign({}, opt, { prep: 3 })); }, 600); return; }
      toast('The microphone stopped. Your answer so far is saved.'); finish(); };
    rec.onText = function(x){ LS.spoke = true; document.getElementById('lsheard').textContent = x; };
    rec.start();
    LS.finishNow = finish;
    setTimeout(function(){ var f = document.getElementById('lsfin'); if (f && !finished) f.disabled = false; }, (opt.minSecs || 5) * 1000);
    document.getElementById('lsfin').onclick = finish;
    stopCd = lsCountdown(cd, opt.secs, finish);
  };
  LS.finishNow = function(){ started = true; finish(); };
  document.getElementById('lsskip').onclick = startRec;
  stopCd = lsCountdown(cd, opt.prep, startRec);
}
/* What the browser did while recording (sent with Part 2, so the admin can see why "no speech" happens). */
function lsNote(r, tries){
  var m = r.m || {}, D = LS.diag || (LS.diag = { errs: [], results: 0, restarts: 0, voiced: 0, meter: false, freed: false, rerecords: 0, secs: 0, recorded: 0 });
  (m.errs || []).forEach(function(e){ if (D.errs.indexOf(e) < 0) D.errs.push(e); });
  D.results += m.results || 0; D.restarts += m.restarts || 0; D.voiced += m.voiced || 0; D.meter = D.meter || !!m.audio; D.freed = D.freed || !!m.freed;
  D.secs += m.total || 0; if (m.rec) D.recorded++; if (tries) D.rerecords = Math.max(D.rerecords, tries);
}
/* A recording goes to the website only when the browser caught few words. */
function lsAudioIfNeeded(r, minWords){ var w = String(r.text || '').split(/\s+/).filter(Boolean).length; return r.audio && w < minWords ? r.audio : null; }
function lsReadAloud(t, listen){
  var res = { read: null, speak: [] };
  var next = function(i){
    if (LS.ended) return lsSubmit(t, listen, res.read, res.speak, true, '', LS.stream);
    if (i >= t.speak.length) return lsSubmit(t, listen, res.read, res.speak, true, '', LS.stream);
    var s = t.speak[i];
    lsRecordStep({ title: '🎤 Speaking' + (t.speak.length > 1 ? ' ' + (i + 1) + ' of ' + t.speak.length : '') + ' (' + s.secs + ' seconds)',
      body: '<p class="lsq">' + esc(s.q) + '</p><ul class="lshelp">' + s.help.map(function(h){ return '<li>' + esc(h) + '</li>'; }).join('') + '</ul>' +
        '<p class="muted">Think for ' + s.prep + ' seconds, then speak for up to ' + s.secs + ' seconds. Try to speak for the whole time.</p>',
      prep: s.prep, secs: s.secs, minSecs: 15,
      onDone: function(r){ res.speak.push({ text: r.text, m: r.m, audio: lsAudioIfNeeded(r, 10) }); next(i + 1); } });
  };
  lsRecordStep({ title: '🎤 Read aloud (pronunciation)', body: '<p>Read these sentences aloud <b>once</b>, clearly and not too fast.</p><div class="lsread">' + t.read.map(function(x){ return '<p>' + esc(x) + '</p>'; }).join('') + '</div>',
    prep: t.readPrep || 15, secs: 12 + 6 * t.read.length, minSecs: 4,
    onDone: function(r){ res.read = { text: r.text, secs: r.m.total || 0, audio: lsAudioIfNeeded(r, 4) }; next(0); } });
}
function lsSubmit(t, listen, read, speak, canSpeak, why, stream){
  var meP = myStu(); if (meP && meP.preview){ LS.active = false; try { stream && stream.getTracks().forEach(function(x){ x.stop(); }); } catch (e) {} app.innerHTML = '<div class="notice">👁 <b>Preview:</b> answers are not sent. This is what the student does in Part 2.</div><a class="btn" href="' + BASE + '">Back to quizzes</a>'; return; }
  LS.active = false; if (LS.onVis) document.removeEventListener('visibilitychange', LS.onVis);
  try { stream && stream.getTracks().forEach(function(x){ x.stop(); }); } catch (e) {}
  var hasAudio = (read && read.audio) || (speak || []).some(function(s){ return s && s.audio; });
  app.innerHTML = '<p class="loading">Sending your answers…' + (hasAudio ? ' Your recording is being turned into text. This can take up to a minute.' : '') + '</p>';
  var submitKey = 'speak-submit-' + t.key;
  var submitId = lstore(submitKey) || ('SP' + Date.now().toString(36) + Math.random().toString(36).slice(2, 8));
  lstore(submitKey, submitId);
  var p = { key: t.key, sid: t.me.sid, submitId: submitId, listen: listen, read: read, speak: speak || [], canSpeak: canSpeak, browser: lsBrowser(),
    integrity: { leaves: LS.leaves, ended: LS.ended, translated: LS.translated || 0 },
    diag: Object.assign({ page: window.LS_EXTERNAL ? 'github' : 'website', perm: LS.perm || '', mode: LS.mode || '', sr: !!lsSR(), check: LS.check || null, ua: String(navigator.userAgent || '').slice(0, 160) }, LS.diag || {}) };
  (function attempt(n){
    call('submitListenSpeak', p).then(function(res){ lstore(submitKey, null); window.scrollTo(0, 0); lsRenderReview(res.review, res.ai, t.me.sid, res.id); })
      .catch(function(e){ var m = errMsg(e);
        if (m.indexOf('ALREADY_SUBMITTED') > -1) return lsLoadReview(t.me.sid, false);
        if (m.indexOf('AUDIO_TOO_LARGE') > -1) { app.innerHTML = '<div class=\"err\">Your recording is too large. Please record a shorter answer.</div><button class=\"btn\" id=\"lsretry\">Record again</button>'; document.getElementById('lsretry').onclick = function(){ lsReadAloud(t, listen); }; return; }
        if (m.indexOf('RECORDING_SAVE_FAILED') > -1) { app.innerHTML = '<div class=\"err\">The recording could not be uploaded. Please check your connection and try again.</div><button class=\"btn\" id=\"lsretry\">Try again</button>'; document.getElementById('lsretry').onclick = function(){ attempt(0); }; return; }
        if (n < 4) return setTimeout(function(){ attempt(n + 1); }, 1500 * (n + 1));
        app.innerHTML = '<div class="err">' + esc(m) + '</div><button class="btn" id="lsretry">Try again</button>';
        document.getElementById('lsretry').onclick = function(){ attempt(0); }; });
  })(0);
}

/* ── results (students) and details (instructors) ── */
function lsHighlight(text, mistakes){
  var h = esc(text || '');
  (mistakes || []).forEach(function(m){
    var w = esc(m.said).replace(/[.*+?^${}()|[\]\\]/g, '\\$&').replace(/\s+/g, '\\s+');
    if (w) h = h.replace(new RegExp('(' + w + ')', 'i'), '<mark title="Better: ' + esc(m.better).replace(/"/g, '&quot;') + '">$1</mark>');
  });
  return h;
}
function lsReviewHtml(r, opts){
  opts = opts || {};
  var html = '';
  if (r.listen){
    html += '<div class="paper"><h2 style="margin-top:0">🎧 Listening: ' + (r.listening == null ? '—' : r.listening + ' / 5') + '</h2>' +
      r.listen.qs.map(function(x, i){
        var ok = x.chosen === x.answer;
        return '<div class="rv' + (ok ? '' : ' no') + '"><div class="qt">' + (i + 1) + '. ' + esc(x.q) + ' ' + (ok ? '✔' : '✘') + '</div>' + x.options.map(function(o, j){
          return '<div class="o ' + (j === x.answer ? 'right' : j === x.chosen ? 'wrong' : '') + '">' + 'abc'.charAt(j) + '. ' + esc(o) + (j === x.chosen ? ' ← your answer' : '') + '</div>'; }).join('') + '</div>';
      }).join('') +
      '<div class="rv"><div class="qt">5. Dictation: ' + (r.dictation === null ? '—' : r.dictation + '% correct') + '</div><div class="o">You wrote: ' + esc(r.listen.dictSaid || '—') + '</div><div class="o right">' + esc(r.listen.dict) + '</div></div>' +
      '<details><summary>Show what you heard (the text)</summary><div class="aibox" style="margin-top:8px">' + r.listen.lines.map(function(l){ return '<b>' + esc(l[0]) + ':</b> ' + esc(l[1]); }).join('<br>') + '</div>' +
      '<button class="btn small ghost" id="lsreplay" style="margin-top:8px">▶ Listen again</button></details></div>';
  }
  if (r.status === 'speaking later'){
    html += '<div class="paper"><h2 style="margin-top:0">🎤 Speaking</h2><p>You have not done the speaking yet. Open this page in <b>Chrome or Safari</b> and do it while the quiz is open.</p>' + (r.due ? '<p><b>' + (r.lapsed ? 'This was due on ' : 'Please do it by ') + esc(r.due) + '.</b>' + (r.lapsed ? ' Do it now: your instructor has been told.' : '') + '</p>' : '') +
      (opts.instructor ? '' : '<a class="btn red" href="' + lsLink(r.key) + '">Do the speaking now</a>') + '</div>';
    return html;
  }
  html += '<div class="paper"><h2 style="margin-top:0">🎤 Read aloud: ' + (r.read == null ? '—' : r.read + '% of words clear') + '</h2>' +
    '<p class="lsreadrv">' + (r.readWords || []).map(function(w){ return '<span class="' + (w[1] ? 'okw' : 'missw') + '">' + esc(w[0]) + '</span>'; }).join(' ') + '</p>' +
    '<p class="muted" style="margin:0 0 6px">Green = the browser understood the word. Red = practise it.</p>' +
    ((r.practise || []).length ? '<p style="margin:8px 0 4px;font-weight:700">Practise these words (press to listen):</p><div class="lswords">' + r.practise.map(lsListenBtn).join('') + '</div>' : '<p>Great pronunciation!</p>') + '</div>';
  html += '<div class="paper"><h2 style="margin-top:0">🎤 Speaking' + (r.total != null && r.total !== undefined ? ': ' + r.total + ' / 20' : '') + '</h2>';
  if (r.status === 'waiting for AI') html += '<p id="lswait"><span class="spin"></span>' + ((r.pending || 0) ? 'Your recording is being turned into text, then the AI will mark it. Check <b>My results</b> later — you don\'t need to do anything.' : 'Your speaking feedback is being prepared. ' + (opts.aiNow ? 'This takes a few seconds…' : 'Check <b>My results</b> later.')) + '</p>';
  if (r.status === 'retake' && r.autoNote && !opts.instructor) html += '<div class="notice">' + esc(r.autoNote) + '</div>';
  if (r.status === 'marked' && r.autoNote && !opts.instructor) html += '<div class="notice">' + esc(r.autoNote) + '</div>';
  if (r.status === 'no speech') html += '<div class="notice">We could not hear any speech. Check your microphone and speak clearly. Press <b>Redo the speaking</b> on the quiz website.</div>';
  if (r.status === 'needs review') html += '<div class="notice">' + (opts.instructor ? '<b>Needs review:</b> the student spoke, but no words were recognised. Give a score below, or a retake.' + (r.autoNote ? '<br><span class="muted">The student was told: “' + esc(r.autoNote) + '”</span>' : '') : esc(r.autoNote || 'We heard your voice, but we couldn\'t hear your words clearly. Your instructor will check your speaking.') + (r.retake ? ' Press <b>Redo the speaking</b> on the quiz website.' : '')) + '</div>';
  if ((r.scores || []).length){
    html += '<div class="lsscores">' + r.scores.map(function(c){ return '<div><b>' + (c.score == null ? '…' : c.score + '/4') + '</b><span>' + esc(c.name) + '</span></div>'; }).join('') + '</div>';
  }
  (r.speak || []).forEach(function(s, i){
    html += '<div class="lsans"><p class="lsq">' + ((r.speak || []).length > 1 ? (i + 1) + '. ' : '') + esc(s.q) + '</p>' +
      '<div class="aibox"><b>What the browser heard:</b><br>' + (s.text ? lsHighlight(s.text, r.feedback && r.feedback.mistakes) : '<i>(nothing)</i>') + '</div>' +
      (s.m ? '<p class="muted" style="margin:4px 0 0">' + s.m.secs + ' seconds · ' + s.m.words + ' words · ' + s.m.wpm + ' words a minute · ' + s.m.pauses + ' long pause' + (s.m.pauses === 1 ? '' : 's') + '</p>' : '') +
      (r.feedback && r.feedback.corrected && r.feedback.corrected[i] ? '<div class="aibox good"><b>A better version:</b><br>' + esc(r.feedback.corrected[i]) + '</div>' : '') + '</div>';
  });
  if (r.feedback){
    if ((r.feedback.mistakes || []).length) html += '<p style="margin:10px 0 4px;font-weight:700">Your mistakes</p><ul class="wlist">' + r.feedback.mistakes.map(function(m){ return '<li>You said: "' + esc(m.said) + '" → Better: "' + esc(m.better) + '"</li>'; }).join('') + '</ul>';
    if ((r.feedback.tips || []).length) html += '<p style="margin:10px 0 4px;font-weight:700">Tips for next time</p><ul class="wlist">' + r.feedback.tips.map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul>';
    html += '<p class="muted" style="font-size:12px">The browser sometimes hears words wrongly, and it can hide small mistakes. Your instructor can check this mark.</p>';
  }
  if (r.comment) html += '<div class="notebox"><b>Note from ' + esc(r.instructor || 'your instructor') + ':</b> ' + esc(r.comment) + '</div>';
  html += '</div>';
  return html;
}
function lsRenderReview(r, aiNow, sid, id){
  if (!r){ app.innerHTML = '<div class="none">No Part 2 answers yet.</div>'; return; }
  app.innerHTML = '<div class="bar noprint"><h2 style="margin:0">Part 2: Listening &amp; Speaking — your result</h2><span class="sp"></span><a class="btn ghost" href="' + BASE + '?view=results">My results</a></div>' +
    (r.counts ? '<div class="notice">Added to your quiz mark: <b>Listening ' + (r.lsPoints && r.lsPoints.listening != null ? r.lsPoints.listening : 0) + ' / 5</b> and <b>Speaking ' + (r.lsPoints && r.lsPoints.speaking != null ? r.lsPoints.speaking + ' / 5' : (r.status === 'waiting for AI' ? '(being marked)' : '0 / 5')) + '</b> (your speaking score out of 20, divided by 4).</div>'
      : '<div class="notice">Practice: these scores do not change the mark of this test.</div>') + lsReviewHtml(r, { aiNow: aiNow });
  lsWireSay(); var rp = document.getElementById('lsreplay'); if (rp && r.listen) rp.onclick = function(){ lsPlayLines(r.listen.lines); };
  if (r.status === 'waiting for AI' && aiNow){
    (function poll(n){
      call('markSpeaking', id || r.id).then(function(x){
        if (x.status === 'marked') return call('getMySpeaking', r.key, sid).then(function(r2){ lsRenderReview(r2, false, sid); });
        if (n < 6) return setTimeout(function(){ poll(n + 1); }, 4000);
        var w = document.getElementById('lswait'); if (w) w.innerHTML = 'Your speaking feedback is being prepared. It will be ready in a few minutes: check <b>My results</b> later.';
      }).catch(function(){ if (n < 3) setTimeout(function(){ poll(n + 1); }, 5000); });
    })(0);
  }
}

/* ── instructors: Speaking tab ── */
function renderSpeaking(){
  var pane = document.getElementById('pane'), all = state.data.speaking || [], f = state.spf || (state.spf = { level: '', key: '', group: '', only: '' });
  if (!all.length){ pane.innerHTML = '<div class="card empty"><strong>No listening &amp; speaking answers yet.</strong><br>After Part 1 of a weekly quiz or a mock test, students go on to Part 2 (listening and speaking, practice only). Their answers appear here.</div>'; return; }
  var vals = function(k){ return uniq(all.map(function(r){ return String(r[k]); })); };
  var list = all.filter(function(r){ return (!f.level || r.level === f.level) && (!f.key || r.key === f.key) && (!f.group || r.group === f.group) &&
    (!f.only || (f.only === 'flags' ? r.flags : f.only === 'wait' ? r.status === 'waiting for AI' : f.only === 'retake' ? !!r.retake : f.only === 'review' ? r.status === 'needs review' : r.total != null && r.total < 10)); })
    .sort(function(a, b){ return b.submitted - a.submitted; });
  var sel = function(k, label, opts){ return '<label>' + label + ' <select data-spf="' + k + '"><option value="">All</option>' + opts.map(function(o){ return '<option' + (o === f[k] ? ' selected' : '') + '>' + esc(o) + '</option>'; }).join('') + '</select></label>'; };
  var marked = list.filter(function(r){ return r.total != null && !r.retake; }), avg = marked.length ? Math.round(marked.reduce(function(s, r){ return s + r.total; }, 0) / marked.length * 10) / 10 : null;
  var li = list.filter(function(r){ return r.listening != null; }), lavg = li.length ? Math.round(li.reduce(function(s, r){ return s + r.listening; }, 0) / li.length * 10) / 10 : null;
  pane.innerHTML = '<div class="notice" style="margin-top:0">Part 2 of each weekly quiz and mock test: listening, read-aloud and free speaking. In <b>weekly quizzes it counts: Listening 5 + Speaking 5 points</b> (speaking out of 20 ÷ 4). In mock tests it is practice. ' +
    'The AI marks speaking from what the browser heard; you can add a comment (the student sees it) and change the score. ⚑ notes are for you only.</div>' +
    (state.data.me && state.data.me.role === 'Admin' && !state.data.me.viewAs ? '<div class="ctlbox" style="margin-top:0"><h3>🤖 AI marking backlog <span class="muted" style="font-weight:400;font-size:13px">(only you see this)</span></h3><div id="aibOut"><p class="loading">Counting…</p></div></div>' : '') +
    (state.data.me && state.data.me.role === 'Admin' && !state.data.me.viewAs ? '<details class="ctlbox" id="sphealth"><summary><b>🩺 Speaking health</b> (only you see this)</summary><div id="sphOut"><p class="loading">Loading…</p></div></details>' : '') +
    '<div class="ctlrow" style="flex-wrap:wrap;margin:10px 0">' + sel('level', 'Level', vals('level')) + sel('key', 'Quiz', vals('key')) + sel('group', 'Group', vals('group')) +
    '<label>Show <select data-spf="only"><option value="">Everyone</option><option value="help"' + (f.only === 'help' ? ' selected' : '') + '>Under 10/20</option><option value="flags"' + (f.only === 'flags' ? ' selected' : '') + '>⚑ With notes</option><option value="wait"' + (f.only === 'wait' ? ' selected' : '') + '>Waiting for the AI</option><option value="retake"' + (f.only === 'retake' ? ' selected' : '') + '>Retake to do</option><option value="review"' + (f.only === 'review' ? ' selected' : '') + '>Needs review</option></select></label></div>' +
    '<div class="stats" style="grid-template-columns:repeat(3,1fr)"><div class="stat"><b>' + list.length + '</b><span>Answers</span></div><div class="stat"><b>' + (avg === null ? '—' : avg + ' / 20') + '</b><span>Speaking average</span></div><div class="stat"><b>' + (lavg === null ? '—' : lavg + ' / 5') + '</b><span>Listening average</span></div></div>' +
    '<div class="tablewrap"><table><thead><tr><th>Student</th><th>Group</th><th>Quiz</th><th class="n">Listening</th><th class="n">Read aloud</th><th class="n">Speaking</th><th></th><th></th></tr></thead><tbody>' +
    list.map(function(r){
      return '<tr><td><b>' + esc(r.name) + '</b><br><span class="muted">' + esc(r.sid) + '</span></td><td>' + esc(r.group) + '</td><td>' + esc(r.key) + '</td>' +
        '<td class="n">' + (r.listening == null ? '—' : r.listening + '/5') + '</td><td class="n">' + (r.read == null ? '—' : r.read + '%') + '</td>' +
        '<td class="n"><b>' + (r.retake ? '<span style="color:var(--red-dark)">' + (r.status === 'needs review' ? 'Needs review · retake' : 'Retake to do') + '</span>' : r.total != null ? r.total + '/20' : r.status === 'speaking later' ? 'Not done' : r.status === 'waiting for AI' ? 'AI soon' : r.status === 'needs review' ? '<span style="color:#B07A00">Needs review</span>' : '—') + '</b>' + (r.adjusted ? '<br><span class="muted">changed</span>' : '') + '</td>' +
        '<td>' + (r.flags ? '<span class="flag">⚑ ' + r.flags + '</span>' : '') + (r.comment ? ' 📝' : '') + '</td><td><button class="btn small" data-sp="' + esc(r.id) + '">Open</button></td></tr>';
    }).join('') + '</tbody></table></div>';
  pane.querySelectorAll('[data-spf]').forEach(function(s){ s.onchange = function(){ f[s.dataset.spf] = s.value; renderSpeaking(); }; });
  pane.querySelectorAll('[data-sp]').forEach(function(b){ b.onclick = function(){ openSpeaking(b.dataset.sp); }; });
  aiBacklogBox();
  var hd = document.getElementById('sphealth');
  if (hd){ hd.ontoggle = function(){ if (hd.open && !hd.dataset.loaded){ hd.dataset.loaded = '1'; spHealth(); } }; if (state.sphLast){ hd.dataset.loaded = '1'; hd.open = true; spHealth(state.sphLast.h, state.sphLast.extra); state.sphLast = null; } }
}
function aiBacklogBox(){
  var out = document.getElementById('aibOut'); if (!out) return;
  var draw = function(b, note){
    var ns = b.noSpeech || {}, list = function(o){ return Object.keys(o || {}).sort(function(x, y){ return o[y] - o[x]; }).map(function(k){ return '<li>' + esc(k) + ': <b>' + o[k] + '</b></li>'; }).join(''); };
    out.innerHTML = (note || '') + '<div class="stats" style="grid-template-columns:repeat(3,1fr);margin-top:0"><div class="stat"><b' + (b.essays ? ' style="color:var(--red-dark)"' : '') + '>' + b.essays + '</b><span>Essays not marked' + (b.essays ? ' (oldest ' + b.essaysOldestHours + ' h)' : '') + '</span></div>' +
      '<div class="stat"><b' + (b.speakingStuck ? ' style="color:var(--red-dark)"' : '') + '>' + b.speakingStuck + '</b><span>Speaking stuck over 1 h (' + b.speakingWaiting + ' waiting)</span></div>' +
      '<div class="stat"><b>' + ns.total + '</b><span>"No speech" or "needs review" (' + ns.beforeFix + ' before 24 Oct)</span></div></div>' +
      '<p style="margin:6px 0"><b>Marker:</b> every 10 minutes, oldest first, ' + b.models + ' free models in turn' + (b.resting.length ? ' · resting now: ' + esc(b.resting.join(', ')) : ' · all ready') +
      (b.lastRun ? ' · last run ' + esc(b.lastRun.at) + ': ' + b.lastRun.r.essays + ' essays, ' + b.lastRun.r.speaking + ' speaking' + (b.lastRun.r.auto ? ', ' + b.lastRun.r.auto + ' automatic' : '') + (b.lastRun.r.stoppedEarly ? ' (stopped: every model resting)' : '') : '') + '</p>' +
      '<p style="margin:6px 0"><b>System:</b> ' + (b.health && b.health.errors && b.health.errors.length ? '<details style="display:inline"><summary style="display:inline;color:var(--red-dark)">last ' + b.health.errors.length + ' errors logged</summary><ul class="wlist" style="font-size:12px">' + b.health.errors.map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul></details>' : 'no errors logged') + ' · last backup: ' + esc((b.health && b.health.backup) || 'none yet') + '</p>' +
      '<p style="margin:6px 0"><b>Needs review</b> (spoke, but no words): ' + (b.needsReview || 0) + ' · <button class="btn small ghost" id="aibRecheck">Re-check "no speech" rows</button></p>' +
      ((b.problems || []).length ? '<details><summary>Last AI problems (' + b.problems.length + ')</summary><ul class="wlist" style="font-size:12px">' + b.problems.map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul></details>' : '') +
      (ns.total ? '<details><summary>Why "no speech"?</summary><div class="two" style="display:grid;grid-template-columns:1fr 1fr;gap:12px"><div><b>Cause</b><ul class="wlist">' + list(ns.causes) + '</ul></div><div><b>Device / browser</b><ul class="wlist">' + list(ns.browsers) + '</ul></div></div></details>' : '') +
      '<button class="btn small" id="aibRun">Run the marker now</button> <button class="btn small ghost" id="aibTest">Test each AI model</button>';
    document.getElementById('aibRecheck').onclick = function(){ var bt = this; bt.disabled = true;
      call('recheckNoSpeech', state.token, false).then(function(x){ bt.disabled = false;
        modal('<h3>Re-check "no speech"</h3><p>' + x.noSpeech + ' rows are "no speech". <b>' + x.toNeedsReview + '</b> of them had a long recording (the student spoke, but the browser recognised no words): they become <b>Needs review</b>. ' + x.stayNoSpeech + ' stay "no speech" (silent or very short).</p><p class="muted">No audio was saved for these older rows, so they cannot be turned into text. Students still see "Redo the speaking", and instructors can give a score. Nothing is deleted.</p>', 'Change ' + x.toNeedsReview + ' rows', function(){
          call('recheckNoSpeech', state.token, true).then(function(y){ toast(y.toNeedsReview + ' rows → Needs review'); aiBacklogBox(); refreshSpeaking(); }).catch(function(e){ toast(errMsg(e)); }); }); })
        .catch(function(e){ bt.disabled = false; toast(errMsg(e)); }); };
    document.getElementById('aibTest').onclick = function(){ var bt = this; bt.disabled = true; bt.textContent = 'Testing… (about a minute)';
      call('aiTestModels', state.token).then(function(list){ bt.disabled = false; bt.textContent = 'Test each AI model';
        var n = list.filter(function(x){ return x.ok; }).length;
        modal('<h3>AI models: ' + n + ' of ' + list.length + ' work right now</h3><div class="tablewrap"><table><thead><tr><th>Provider</th><th>Model</th><th>Result</th></tr></thead><tbody>' +
          list.map(function(x){ return '<tr><td>' + esc(x.p) + '</td><td>' + esc(x.m) + '</td><td>' + (x.ok ? '✅ works' : '❌ ' + (x.code ? x.code + ' · ' : '') + esc(x.msg)) + (x.resting ? '<br><span class="muted">resting: ' + esc(x.resting) + '</span>' : '') + '</td></tr>'; }).join('') +
          '</tbody></table></div><p class="muted">429 = the free limit is used up (it comes back later). 401/403 = the key is wrong. 404 = the model name is wrong.</p>', 'OK', function(){}); })
        .catch(function(e){ bt.disabled = false; bt.textContent = 'Test each AI model'; toast(errMsg(e)); }); };
    document.getElementById('aibRun').onclick = function(){ var bt = this; bt.disabled = true; bt.textContent = 'Marking… (up to 5 minutes)';
      call('runBacklogNow', state.token).then(function(x){ draw(x.backlog, '<div class="notice" style="margin-top:0">Marked now: ' + x.run.essays + ' essays, ' + x.run.speaking + ' speaking' + (x.run.auto ? ', ' + x.run.auto + ' automatically' : '') + (x.run.skipped ? ' (' + esc(x.run.skipped) + ')' : '') + '.</div>'); })
        .catch(function(e){ bt.disabled = false; toast(errMsg(e)); }); };
  };
  call('aiBacklog', state.token).then(function(b){ draw(b); }).catch(function(e){ out.innerHTML = '<div class="err">' + esc(errMsg(e)) + '</div>'; });
}
function spHealth(res, extra0){
  var out = document.getElementById('sphOut'); if (!out) return;
  var draw = function(h, extra){
    var st = h.byStatus || {}, row = function(k, label){ return '<tr><td>' + label + '</td><td class="n"><b>' + (st[k] || 0) + '</b></td></tr>'; };
    out.innerHTML = (extra || '') + '<table style="max-width:520px"><tbody>' +
      '<tr><td>All Part 2 answers</td><td class="n"><b>' + h.total + '</b> (' + h.today + ' in the last 24 h)</td></tr>' +
      row('marked', 'Marked') + row('waiting for AI', 'Waiting for the AI') + row('retake to do', 'Retake to do (no words heard)') + row('speaking later', 'Listening only (speaking not done)') +
      '<tr><td>Marked automatically (AI busy)</td><td class="n"><b>' + h.markedWithoutAi + '</b></td></tr>' +
      '<tr><td>Oldest answer waiting</td><td class="n"><b>' + (h.waitingHours ? h.waitingHours + ' hours' : '—') + '</b></td></tr>' +
      '<tr><td>Microphone tests (recent)</td><td class="n">✅ ' + h.mic.works + ' · ❌ ' + h.mic.blocked + '</td></tr></tbody></table>' +
      '<p style="margin:6px 0"><b>AI:</b> ' + esc(h.ai || 'no key') + ' · <b>15-minute marking job:</b> ' + (h.retryJob ? '✅ on' : '<span style="color:var(--red-dark)">❌ off: run <code>setupEverything</code> once in Apps Script</span>') + '</p>' +
      (h.aiLastError ? '<p class="muted" style="margin:6px 0">Last AI problem: ' + esc(h.aiLastError) + '</p>' : '') +
      '<p class="muted" style="margin:6px 0">Answers still waiting after ' + h.waitHours + ' hours are marked automatically from the speaking time and words, so no student waits for ever.</p>' +
      '<div class="ctlrow"><button class="btn small" id="sphAi">Mark waiting answers now</button> <button class="btn small ghost" id="sphForce">Mark all waiting without the AI</button></div>';
    var go = function(force, b){ b.disabled = true; b.textContent = 'Marking… (up to 5 minutes)';
      call('markWaitingSpeakingNow', state.token, force).then(function(r){ state.sphLast = { h: r.health, extra: '<div class="notice" style="margin-top:0">Marked: ' + r.ai + ' by the AI, ' + r.automatic + ' automatically.</div>' }; refreshSpeaking(); })
        .catch(function(e){ b.disabled = false; toast(errMsg(e)); }); };
    document.getElementById('sphAi').onclick = function(){ go(false, this); };
    document.getElementById('sphForce').onclick = function(){ var b = this; modal('<h3>Mark all waiting answers without the AI?</h3><p>They get a mark from their speaking time and words. You and the instructors can still change any mark.</p>', 'Yes, mark them', function(){ go(true, b); }); };
  };
  if (res) return draw(res, extra0);
  call('speakingHealth', state.token).then(function(h){ draw(h); }).catch(function(e){ out.innerHTML = '<div class="err">' + esc(errMsg(e)) + '</div>'; });
}
function openSpeaking(id){
  var d = openDrawer('Listening & speaking', 'Part 2 of the quiz');
  d.body.innerHTML = '<p class="loading">Loading…</p>';
  call('getSpeakingDetail', state.token, id).then(function draw(r){
    var ro = state.data && state.data.me && state.data.me.viewAs;
    d.body.innerHTML = '<h3 style="margin:0 0 4px">' + esc(r.name) + ' <span class="muted">' + esc(r.sid) + ' · ' + esc(r.group) + ' · ' + esc(r.key) + '</span></h3>' +
      ((r.flags || []).length ? '<div class="flags"><b>Things to check</b> (signs, not proof; talk to the student first):<ul>' + r.flags.map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul></div>' : '') +
      (r.note ? '<p class="muted">AI note: ' + esc(r.note) + '</p>' : '') +
      (r.measures && r.measures.browser ? '<p class="muted" style="font-size:12px">Device: ' + esc(r.measures.browser) + (r.markedBy ? ' · Marked by ' + esc(r.markedBy) : '') + '</p>' : '') +
      '<div class="ctlbox"><h3>📝 Your comment to the student, and the score</h3><p class="muted" style="margin:0 0 6px">The student sees your comment. Change the score only if the AI got it wrong (out of 20; in weekly quizzes it becomes ÷ 4 points of the quiz mark).</p>' +
      '<textarea id="spc" rows="3" style="width:100%"' + (ro ? ' disabled' : '') + '>' + esc(r.comment || '') + '</textarea>' +
      '<div class="ctlrow" style="margin-top:8px"><label>Score <input id="spa" type="number" min="0" max="20" step="0.5" style="width:90px" value="' + (r.adjusted == null || r.adjusted === undefined ? '' : r.adjusted) + '" placeholder="' + (r.total == null || r.total === undefined ? '' : r.total) + '"' + (ro ? ' disabled' : '') + '></label>' +
      '<button class="btn" id="sps"' + (ro ? ' disabled' : '') + '>Save</button></div></div>' +
      lsReviewHtml(r, { instructor: true }) +
      
      '<div class="ctlbox"><h3>Speaking retake</h3>' + (r.retake ? '<p style="margin:0"><b>Retake to do.</b> ' + (r.retake === 'instructor' ? 'You gave a retake.' : 'The browser heard nothing, so the student must do the speaking again.') + ' The student sees a ⚠ box on the quiz website until it is done.</p>'
        : '<p class="muted" style="margin:0 0 6px">The student does the speaking again (read aloud and speaking). The listening mark is kept. Until then the speaking counts as not done.</p><button class="btn ghost" id="sprt"' + (ro || r.status === 'speaking later' ? ' disabled' : '') + '>Give a speaking retake</button>') + '</div>';
    lsWireSay(d.body);
    var rp = d.body.querySelector('#lsreplay'); if (rp && r.listen) rp.onclick = function(){ lsPlayLines(r.listen.lines); };
    var rb = d.body.querySelector('#sprt');
    if (rb) rb.onclick = function(){ modal('<h3>Give a speaking retake?</h3><p>' + esc(r.name) + ' will do the speaking of ' + esc(r.key) + ' again. The current speaking score is removed until the retake.</p>', 'Yes, give a retake', function(){
      rb.disabled = true; call('giveSpeakingRetake', state.token, id).then(function(r2){ toast('Retake given'); draw(r2); refreshSpeaking(); }).catch(function(e){ rb.disabled = false; toast(errMsg(e)); }); }); };
    var sb = d.body.querySelector('#sps');
    if (sb) sb.onclick = function(){ sb.disabled = true; call('saveSpeakingReview', state.token, id, d.body.querySelector('#spc').value, d.body.querySelector('#spa').value)
      .then(function(r2){ toast('Saved'); draw(r2); refreshSpeaking(); }).catch(function(e){ sb.disabled = false; toast(errMsg(e)); }); };
  }).catch(function(e){ d.close(); handleErr(e); });
}
function refreshSpeaking(){ call('getDashboard', state.token, true).then(function(x){ state.data.speaking = x.speaking; if (state.tab === 'speaking') renderSpeaking(); }).catch(function(){}); }

/* ═════════════════════ INSTRUCTOR FEEDBACK (students) ═════════════════════ */
var FB_FACES = ['😞', '🙁', '😐', '🙂', '😀'], FB_SCALE = ['Strongly disagree', 'Disagree', 'Not sure', 'Agree', 'Strongly agree'];
function fbPrivacy(){ return '<div class="notice" style="margin:8px 0"><b>🔒</b> Your instructor will <b>never</b> see your name or Student ID. Please be honest and polite.</div>'; }
function fbLoad(){
  var me = myStu(); if (!me || !me.sid) return;
  call('getFeedbackForm', me.sid).then(function(f){
    var slot = document.getElementById('fbSlot'); if (!slot || !f) return;
    state.fb = f;
    slot.innerHTML = f.done
      ? '<section class="fbcard done"><b>⭐ ' + esc(f.round) + ':</b> thank you, your feedback was sent. <a href="#" id="fbEdit">Change my answers</a></section>'
      : '<section class="fbcard' + (f.required ? ' req' : '') + '"><h3>⭐ ' + esc(f.round) + (f.required ? ' <span class="reqtag">Required</span>' : '') + '</h3><p style="margin:4px 0 10px">Tell us about your English classes with <b>' + esc(f.instructor) + '</b>. It takes 2 minutes. Your instructor will not see your name.' + (f.required ? ' <b>Please do it before your next quiz.</b>' : '') + '</p><button class="btn red" id="fbGo">Give feedback</button></section>';
    if (f.required && !f.done){
      app.querySelectorAll('a.start').forEach(function(a){ if (/[?&]quiz=/.test(a.href) && !/part=ls/.test(a.href) && !a.classList.contains('ghostlink')) a.onclick = function(e){ e.preventDefault();
        modal('<h3>⭐ Feedback first</h3><p>Before your next quiz, please tell us about your English classes. It takes 2 minutes, and your instructor will not see your name.</p>', 'Give feedback', function(){ fbForm(f, a.href); }); }; });
    }
    var b = document.getElementById('fbGo'); if (b) b.onclick = function(e){ e.preventDefault(); fbForm(f); };
    var ed = document.getElementById('fbEdit'); if (ed) ed.onclick = function(e){ e.preventDefault(); call('getMyFeedback', me.sid).then(function(prev){ fbForm(f, null, prev); }).catch(function(){ fbForm(f); }); };
  }).catch(function(){});
}
function fbForm(f, then, prev){
  var me = myStu();
  app.innerHTML = '<div class="paper"><h2 style="margin-top:0">⭐ ' + esc(f.round) + '</h2><p>Your instructor: <b>' + esc(f.instructor) + '</b>. Choose one answer for each sentence.</p>' + fbPrivacy() +
    f.qs.map(function(q, i){ return '<div class="qitem fbq" id="fq' + i + '"><div class="qt">' + (i + 1) + '. ' + esc(q) + '</div><div class="fbscale">' +
      FB_SCALE.map(function(s, j){ return '<label class="fbopt"><input type="radio" name="fq' + i + '" value="' + (j + 1) + '"><span class="face">' + FB_FACES[j] + '</span><span class="fl">' + s + '</span></label>'; }).join('') + '</div></div>'; }).join('') +
    '<div class="qitem"><div class="qt">7. What does your instructor do well? <span class="muted">(optional)</span></div><textarea id="fbGood" rows="3" maxlength="600" style="width:100%"></textarea></div>' +
    '<div class="qitem"><div class="qt">8. What could your instructor do better? <span class="muted">(optional)</span></div><textarea id="fbBetter" rows="3" maxlength="600" style="width:100%"></textarea></div>' +
    '<p class="muted" style="font-size:13px">You can write in English or Arabic.</p>' +
    '<button class="btn red" id="fbSend">Send my feedback</button> <a class="btn ghost" href="' + BASE + '">Cancel</a></div>';
  if (prev){
    (prev.q || []).forEach(function(v, i){ var x = app.querySelector('input[name="fq' + i + '"][value="' + v + '"]'); if (x){ x.checked = true; x.closest('.fbopt').classList.add('sel'); } });
    document.getElementById('fbGood').value = prev.good || ''; document.getElementById('fbBetter').value = prev.better || '';
    document.getElementById('fbSend').textContent = 'Save my changes';
  }
  app.querySelectorAll('.fbopt input').forEach(function(x){ x.onchange = function(){ var box = x.closest('.fbscale'); box.querySelectorAll('.fbopt').forEach(function(l){ l.classList.toggle('sel', l.querySelector('input').checked); }); }; });
  document.getElementById('fbSend').onclick = function(){
    var q = f.qs.map(function(x, i){ var c = app.querySelector('input[name="fq' + i + '"]:checked'); return c ? Number(c.value) : 0; });
    var miss = q.indexOf(0); if (miss > -1){ toast('Please answer sentence ' + (miss + 1) + '.'); document.getElementById('fq' + miss).scrollIntoView({ block: 'center' }); return; }
    var b = this; b.disabled = true; b.textContent = 'Sending…';
    call('submitFeedback', { sid: me.sid, q: q, good: document.getElementById('fbGood').value, better: document.getElementById('fbBetter').value }).then(function(){
      window.scrollTo(0, 0);
      app.innerHTML = '<div class="paper" style="text-align:center"><div style="font-size:44px">🙏</div><h2>Thank you!</h2><p>Your feedback was sent. Your instructor will not see your name.</p>' +
        (then ? '<a class="btn red" href="' + esc(then) + '">Start my quiz now</a> ' : '') + '<a class="btn' + (then ? ' ghost' : '') + '" href="' + BASE + '">Back to quizzes</a></div>';
    }).catch(function(e){ b.disabled = false; b.textContent = 'Send my feedback'; toast(errMsg(e)); });
  };
}

/* ═════════════════════ INSTRUCTOR FEEDBACK (instructors and admin) ═════════════════════ */
function fbBar(v){ if (v === null || v === undefined) return '—'; var c = v >= 4 ? 'var(--ok)' : v >= 3 ? '#B07A00' : 'var(--red-dark)';
  return '<span style="display:inline-flex;align-items:center;gap:6px"><span style="display:inline-block;width:70px;height:8px;background:#E6ECF1;border-radius:4px"><span style="display:block;height:8px;width:' + Math.round(v / 5 * 100) + '%;background:' + c + ';border-radius:4px"></span></span><b>' + v + '</b></span>'; }
function renderFeedback(){
  var pane = document.getElementById('pane'); pane.innerHTML = '<p class="loading">Loading…</p>';
  call('getFeedbackResults', state.token).then(function(d){ state.fbData = d; drawFeedback(d); }).catch(function(e){ pane.innerHTML = '<div class="err">' + esc(errMsg(e)) + '</div>'; });
}
function drawFeedback(d){
  var pane = document.getElementById('pane'), R = d.round, html = '';
  var shortQ = ['Explains clearly', 'On time', 'Chances to speak', 'Helps with mistakes', 'Respectful, helpful', 'I am improving'];
  if (d.admin){
    html += '<div class="ctlbox" style="margin-top:0"><h3>⭐ Student feedback on instructors</h3><p class="muted" style="margin:0 0 8px">Students rate their own instructor (6 sentences, 1–5) and can write comments. They are told: <i>"Your instructor will never see your name or Student ID."</i> Only you see names.</p>' +
      (R ? '<p style="margin:0 0 8px"><b>' + esc(R.name) + '</b> · ' + (R.open ? '<span style="color:var(--ok)">● open for students</span>' : '● closed') + ' · ' + (R.shared ? 'results shared with instructors (no names, at least ' + d.min + ' answers)' : 'not shared with instructors') + ' · ' + (R.required ? '<b>required before the next quiz</b>' : 'optional') + '</p>' +
        '<div class="ctlrow"><button class="btn small" id="fbOpen">' + (R.open ? 'Close for students' : 'Open for students') + '</button> <button class="btn small ghost" id="fbShare">' + (R.shared ? 'Stop sharing with instructors' : 'Share results with instructors') + '</button> <button class="btn small ghost" id="fbReq">' + (R.required ? 'Make it optional' : 'Make it required') + '</button> <button class="btn small ghost" id="fbCsv">Download CSV</button></div>' : '') +
      '<div class="ctlrow" style="margin-top:10px"><input id="fbName" placeholder="Round name, e.g. Midterm feedback, Fall 2026" style="max-width:320px"> <button class="btn small red" id="fbStart">Start a new round</button></div></div>';
    if (R && d.all.n){
      html += '<div class="stats" style="grid-template-columns:repeat(3,1fr)"><div class="stat"><b>' + d.all.n + '</b><span>Answers</span></div><div class="stat"><b>' + d.all.overall + ' / 5</b><span>Average, all instructors</span></div><div class="stat"><b>' + d.instructors.filter(function(i){ return i.n; }).length + '</b><span>Instructors with answers</span></div></div>' +
        '<div class="tablewrap"><table class="fbtab"><thead><tr><th>Instructor</th><th class="n">Answers</th>' + shortQ.map(function(q){ return '<th class="n">' + q + '</th>'; }).join('') + '<th class="n">Overall</th><th></th></tr></thead><tbody>' +
        d.instructors.map(function(i, k){ return '<tr><td><b>' + esc(i.name) + '</b></td><td class="n">' + i.n + (i.students ? ' <span class="muted">of ' + i.students + '</span>' : '') + '</td>' +
          (i.n ? i.avg.map(function(v){ return '<td class="n">' + v + '</td>'; }).join('') + '<td class="n"><b style="color:' + (i.overall >= 4 ? 'var(--ok)' : i.overall >= 3 ? '#B07A00' : 'var(--red-dark)') + '">' + i.overall + '</b></td><td><button class="btn small" data-fbi="' + k + '">Open</button></td>' : '<td colspan="' + (shortQ.length + 2) + '" class="muted">No answers yet</td>') + '</tr>'; }).join('') +
        '</tbody></table></div>';
    } else if (R) html += '<div class="card empty">No answers yet in this round.</div>';
  } else {
    if (!R || !R.shared) html += '<div class="card empty"><strong>No student feedback to show yet.</strong><br>When Speak Up management shares a feedback round, your results appear here (averages and comments, never names).</div>';
    else if (!d.mine.enough) html += '<div class="card empty"><strong>' + esc(R.name) + '</strong><br>' + d.mine.n + ' answer' + (d.mine.n === 1 ? '' : 's') + ' so far. Results are shown from ' + d.min + ' answers, to protect students\' privacy.</div>';
    else {
      html += '<div class="ctlbox" style="margin-top:0"><h3>⭐ ' + esc(R.name) + ': what your students say</h3><p class="muted" style="margin:0">' + d.mine.n + ' answers. 1 = strongly disagree, 5 = strongly agree. You never see names.</p></div>' +
        '<div class="tablewrap"><table><thead><tr><th>Sentence</th><th>You</th><th class="n">All instructors</th></tr></thead><tbody>' +
        d.qs.map(function(q, i){ return '<tr><td>' + esc(q) + '</td><td>' + fbBar(d.mine.avg[i]) + '</td><td class="n">' + (d.all.avg[i] === null ? '—' : d.all.avg[i]) + '</td></tr>'; }).join('') +
        '<tr><td><b>Overall</b></td><td>' + fbBar(d.mine.overall) + '</td><td class="n"><b>' + d.all.overall + '</b></td></tr></tbody></table></div>' +
        '<div class="two" style="display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:12px"><div class="ctlbox"><h3>👍 What you do well</h3>' + (d.mine.good.length ? '<ul class="wlist">' + d.mine.good.map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul>' : '<p class="muted">No comments.</p>') + '</div>' +
        '<div class="ctlbox"><h3>💡 What you could do better</h3>' + (d.mine.better.length ? '<ul class="wlist">' + d.mine.better.map(function(x){ return '<li>' + esc(x) + '</li>'; }).join('') + '</ul>' : '<p class="muted">No comments.</p>') + '</div></div>';
    }
  }
  pane.innerHTML = html;
  var after = function(x){ state.fbData = x; drawFeedback(x); };
  var st = document.getElementById('fbStart'); if (st) st.onclick = function(){ var n = document.getElementById('fbName').value.trim(); if (!n){ toast('Write a name for the round.'); return; }
    modal('<h3>Start "' + esc(n) + '"?</h3><p>Students see a "Give feedback" card on their home page. A new round starts empty (the old round is kept in the sheet).</p>', 'Start', function(){ call('setFeedbackRound', state.token, { start: n }).then(after).catch(function(e){ toast(errMsg(e)); }); }); };
  var op = document.getElementById('fbOpen'); if (op) op.onclick = function(){ call('setFeedbackRound', state.token, { open: !R.open }).then(after).catch(function(e){ toast(errMsg(e)); }); };
  var sh = document.getElementById('fbShare'); if (sh) sh.onclick = function(){ var go = function(){ call('setFeedbackRound', state.token, { shared: !R.shared }).then(after).catch(function(e){ toast(errMsg(e)); }); };
    if (R.shared) go(); else modal('<h3>Share with instructors?</h3><p>Each instructor sees only their own averages and comments, <b>without names</b>, and only if at least ' + d.min + ' students answered. Comments are shown in random order.</p>', 'Share', go); };
  var rq = document.getElementById('fbReq'); if (rq) rq.onclick = function(){ var go = function(){ call('setFeedbackRound', state.token, { required: !R.required }).then(after).catch(function(e){ toast(errMsg(e)); }); };
    if (R.required) go(); else modal('<h3>Make feedback required?</h3><p>Students who have not answered see a pop-up, and they answer the feedback (2 minutes) before they can start their next quiz. Part 2, retakes and results stay open.</p>', 'Make it required', go); };
  var cv = document.getElementById('fbCsv'); if (cv) cv.onclick = function(){
    var lines = [['Instructor', 'Student', 'Student ID', 'Group', 'Submitted'].concat(d.qs).concat(['Does well', 'Could do better'])];
    d.instructors.forEach(function(i){ i.answers.forEach(function(a){ lines.push([i.name, a.name, a.sid, a.group, a.when].concat(a.q).concat([a.good, a.better])); }); });
    var csv = lines.map(function(row){ return row.map(function(c){ c = String(c); return /[",\n]/.test(c) ? '"' + c.replace(/"/g, '""') + '"' : c; }).join(','); }).join('\r\n');
    var a = document.createElement('a'); a.href = URL.createObjectURL(new Blob(['﻿' + csv], { type: 'text/csv;charset=utf-8' })); a.download = 'instructor-feedback.csv'; document.body.appendChild(a); a.click(); a.remove(); };
  pane.querySelectorAll('[data-fbi]').forEach(function(b){ b.onclick = function(){
    var i = d.instructors[Number(b.dataset.fbi)], dr = openDrawer(i.name + ': student feedback', i.n + ' answers · only you see names');
    dr.body.innerHTML = '<table style="table-layout:fixed;width:100%"><colgroup><col><col style="width:130px"></colgroup><tbody>' + d.qs.map(function(q, k){ return '<tr><td style="white-space:normal">' + esc(q) + '</td><td style="white-space:nowrap">' + fbBar(i.avg[k]) + '</td></tr>'; }).join('') + '<tr><td><b>Overall</b></td><td style="white-space:nowrap">' + fbBar(i.overall) + '</td></tr></tbody></table>' +
      i.answers.map(function(a){ return '<div class="ctlbox"><b>' + esc(a.name) + '</b> <span class="muted">' + esc(a.sid) + ' · ' + esc(a.group) + ' · ' + esc(a.when) + '</span><br>' +
        a.q.map(function(v, k){ return '<span class="muted">' + (k + 1) + ':</span> ' + FB_FACES[v - 1] + ' ' + v; }).join(' &nbsp; ') +
        (a.good ? '<p style="margin:6px 0 0">👍 ' + esc(a.good) + '</p>' : '') + (a.better ? '<p style="margin:4px 0 0">💡 ' + esc(a.better) + '</p>' : '') + '</div>'; }).join(''); }; });
}

document.getElementById('homeLink').href = API || '#';
if (!API || !QUIZKEY || !SID) app.innerHTML = '<div class="none"><strong>Please open Part 2 from the quiz website.</strong><br>Do Part 1 of your weekly quiz, then press "Go to Part 2".</div>';
else lsView();
</script>
</body>
</html>
