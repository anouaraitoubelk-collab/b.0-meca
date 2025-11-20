<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>B.L.K MECA MOBILE - Dépannage & Services Mécaniques</title>
  <meta name="description" content="B.L.K MECA MOBILE : dépannage, remorquage, entretien sur place. Réservez une intervention en quelques clics." />

  <style>
    :root{--accent:#0b79d0;--dark:#0b2440;--muted:#6b7280}
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; margin:0;color:#111}
    header{background:linear-gradient(90deg,var(--accent),#7f0cd7);color:#ffffff1f;padding:24px}
    .container{max-width:1100px;margin:0 auto;padding:18px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:15px;background:rgba(63, 36, 36, 0.582);padding:6px;display:flex;align-items:center;justify-content:center;color:var(--accent);font-weight:700}
    nav{margin-left:auto}
    nav a{color:rgba(94, 49, 49, 0.95);text-decoration:none;margin-left:18px;font-weight:600}

    .hero{display:grid;grid-template-columns:1fr;gap:18px;align-items:center;padding:28px 0}
    .hero h1{font-size:clamp(20px,4vw,34px);margin:0 0 6px}
    .hero p{margin:0 0 12px;color:var(--muted)}
    .cta-row{display:flex;gap:12px;flex-wrap:wrap}
    .btn{background:#ffffff51;color:var(--accent);padding:10px 16px;border-radius:8px;border:0;font-weight:700;cursor:pointer}
    .btn.secondary{background:transparent;border:2px solid rgba(255,255,255,.2);color:#ffffff44}

    main{padding:20px 0}
    .grid-3{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
    .card{border-radius:12px;padding:16px;background:#fcf8fc31;box-shadow:0 4px 14px rgba(11,37,64,0.06)}
    .card h3{margin:0 0 8px}
    .muted{color:var(--muted)}

    form{background:#ffffff2e;padding:16px;border-radius:12px;box-shadow:0 6px 20px rgba(2,6,23,0.06)}
    label{display:block;font-size:13px;margin-top:10px;color:#222}
    input[type=text], input[type=tel], input[type=datetime-local], textarea, select{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9ef;margin-top:6px;font-size:14px}
    textarea{min-height:100px}
    .form-grid{display:grid;grid-template-columns:1fr;gap:12px}
    @media(min-width:760px){.hero{grid-template-columns:1fr 420px}.form-grid{grid-template-columns:1fr 1fr}}

    footer{padding:20px 0;border-top:1px solid #eef2f73a;margin-top:30px}
    .small{font-size:13px;color:var(--muted)}

    .phone-bubble{position:fixed;right:18px;bottom:18px;background:var(--accent);color:#fff;padding:12px 14px;border-radius:999px;box-shadow:0 8px 30px rgba(11,37,64,0.18);display:flex;gap:10px;align-items:center;text-decoration:none}

    .map{width:100%;height:220px;border-radius:10px;overflow:hidden;border:1px solid #e6e9ef}

    .success{background:#ecfdf5;border:1px solid #bbf7d0;color:#065f46;padding:12px;border-radius:8px;margin-top:12px}
    .hidden{display:none}
  </style>
</head>
<body>
  <header>
    <div class="container" style="display:flex;align-items:center">
      <div class="brand">
        <div class="logo">B.L.K</div>
        <div>
          <div style="font-weight:700;color:rgba(10, 10, 10, 0.9)"> MECA MOBILE</div>
          <div style="font-size:13px;color:rgba(10, 10, 10, 0.9)">Dépannage & entretien sur place</div>
        </div>
      </div>
      <nav>
        <a href="#services">Services</a>
        <a href="#demande">Demande</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <div class="container">
    <section class="hero">
      <div>
        <h1>On vient où vous êtes — dépannage et entretien mécanique mobile</h1>
        <p class="muted">Appelez ou envoyez une demande en ligne. Nos techniciens se déplacent rapidement pour réparer, entretenir ou remorquer votre véhicule.</p>
        <div class="cta-row">
          <button class="btn" onclick="document.getElementById('demande').scrollIntoView({behavior:'smooth'})">Demander une intervention</button>
          <a href="tel:+212684964452" class="btn secondary">Appeler maintenant</a>
        </div>

        <div style="margin-top:18px;display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px">
          <div class="card">
            <h3>Intervention 24/7</h3>
            <div class="muted">Dépannage, crevaison, panne moteur, batterie</div>
          </div>
          <div class="card">
            <h3>Techniciens qualifiés</h3>
            <div class="muted">Expérience et outillage professionnel</div>
          </div>
        </div>
      </div>

      <aside>
        <div class="card">
          <h3>Demandez une intervention</h3>
          <form id="requestForm" onsubmit="handleSubmit(event)">
            <div class="form-grid">
              <div>
                <label for="name">Nom complet</label>
                <input id="name" name="name" type="text" required placeholder="nom et prenom">
              </div>
              <div>
                <label for="phone">Téléphone</label>
                <input id="phone" name="phone" type="tel" required placeholder="06 00 00 00 00">
              </div>
            </div>

            <label for="service">Type de service</label>
            <select id="service" name="service" required>
              <option value="Depannage">Dépannage sur place</option>
              <option value="Remorquage">Remorquage</option>
              <option value="Entretien">Entretien / Vidange</option>
              <option value="Batterie">Remplacement batterie</option>
              <option value="pneumatique">changement de pneu et jantes</option>
            </select>

            <label for="location">Adresse / Position</label>
            <input id="location" name="location" type="text" required placeholder="Rue, ville ou point de repère">

            <label for="datetime">Quand ? (optionnel)</label>
            <input id="datetime" name="datetime" type="datetime-local">

            <label for="notes">Description du problème</label>
            <textarea id="notes" name="notes" placeholder="Ex: la voiture ne démarre pas, signe sonore..."></textarea>

            <button class="btn" type="submit" style="margin-top:12px">Envoyer la demande</button>

            <div id="result" class="success hidden" role="status"></div>
          </form>
        </div>

        <div style="margin-top:12px" class="card">
          <h4>Où nous trouver</h4>
          <div class="map" id="mapPlaceholder">
            <!-- Remplacez l'iframe ci-dessous par une vraie carte Google Maps si vous avez une clé -->
            <iframe title="carte" src="https://maps.google.com/maps?q=agadir&t=&z=13&ie=UTF8&iwloc=&output=embed" style="border:0;width:100%;height:100%" loading="lazy"></iframe>
          </div>
        </div>
      </aside>
    </section>

    <main>
      <section id="services">
        <h2>Services</h2>
        <div class="grid-3" style="margin-top:12px">
          <div class="card"><h3>Réparation sur place</h3><div class="muted">Pannes électriques, démarrage, réglages rapides.</div></div>
          <div class="card"><h3>Remorquage</h3><div class="muted">Transport sécurisé vers garage ou domicile.</div></div>
          <div class="card"><h3>Entretien rapide</h3><div class="muted">Vidange, filtres, diagnostic rapide.</div></div>
          <div class="card"><h3>Batterie</h3><div class="muted">Remplacement, recharge, test de batterie.</div></div>
          <div class="card"><h3>Pneumatique</h3><div class="muted">Changement de pneus, réparation crevaison.</div></div>
          <div class="card"><h3>Diagnostic</h3><div class="muted">Analyse OBD2 et détection des pannes.</div></div>
        </div>
      </section>

      <section id="contact" style="margin-top:32px">
        <h2>Contact</h2>
        <p class="muted">Téléphone : +212 6 84 96 44 52<br>Email : discordanouar652@gmail.com</p>
      </section>
    </main>
  </div>

  <footer>
    <div class="container small">© 2025 Unité Mobile Mécanique B.L.K — Tous droits réservés.                                                             *BY Anouar</div>
  </footer>

  <script>
    function handleSubmit(event){
      event.preventDefault();
      const box = document.getElementById('result');
      box.textContent = "Votre demande a été envoyée avec succès *howa hadak* !";
      box.classList.remove('hidden');
    }
  </script>
</body>
</html>
