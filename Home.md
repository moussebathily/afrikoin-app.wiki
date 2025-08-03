<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌍 AfriKoin App – Wiki Officiel</h1>
<p>Bienvenue sur le Wiki officiel de l'application <strong>AfriKoin</strong>, la plateforme panafricaine d'annonces avec intelligence artificielle intégrée, paiement sécurisé, et suivi colis !</p>
<hr>
<h2>📱 À propos d'AfriKoin</h2>
<p>AfriKoin est une application mobile et web qui permet de :</p>
<ul>
<li>
<p>Poster et consulter des <strong>annonces</strong> locales dans toute l'Afrique</p>
</li>
<li>
<p>Profiter de la <strong>modération IA</strong> des images, vidéos et descriptions</p>
</li>
<li>
<p>Effectuer des <strong>paiements sécurisés avec escrow</strong> (Orange Money, Wave, Stripe...)</p>
</li>
<li>
<p>Suivre son <strong>colis avec confirmation client</strong></p>
</li>
</ul>
<p>Disponible en plusieurs langues (Français, Anglais, Arabe, etc.) avec détection automatique de la région 🌍</p>
<hr>
<h2>🚀 Fonctionnalités principales</h2>

Fonction | Description
-- | --
🔍 Recherche intelligente | Filtres dynamiques, géolocalisation, IA de recommandation
📦 Suivi colis | Interface pour suivre l'envoi + bouton de confirmation client
🤖 IA intégrée | Suggestions avant publication, génération de miniatures, modération automatique
🛡️ Paiement sécurisé | Système escrow + historique des paiements sécurisés
📸 Générateur d'images IA | Si l'image est manquante, l'IA peut proposer une illustration stylisée
🌐 Multilingue | Traduction automatique des annonces selon la langue du téléphone


<hr>
<h2>🛠️ Développement</h2>
<h3>Technologies principales</h3>
<ul>
<li>
<p><strong>React Native + Expo</strong> pour le mobile</p>
</li>
<li>
<p><strong>Next.js + Tailwind</strong> pour le site web</p>
</li>
<li>
<p><strong>Supabase</strong> (authentification, base de données, stockage)</p>
</li>
<li>
<p><strong>EAS Build + GitHub Actions</strong> pour les builds Android <code inline="">.aab</code></p>
</li>
</ul>
<hr>
<h2>📦 Publication &amp; CI/CD</h2>
<h3>CI/CD GitHub Actions :</h3>
<ul>
<li>
<p><code inline="">build-deploy-with-changelog.yml</code> → build Android + changelog + tag Git</p>
</li>
<li>
<p><code inline="">build-staging.yml</code> → build APK test (preview)</p>
</li>
<li>
<p><code inline="">.eas.json</code> contient les profils <code inline="">production</code> &amp; <code inline="">preview</code></p>
</li>
</ul>
<h3>Secrets nécessaires :</h3>
<ul>
<li>
<p><code inline="">EAS_TOKEN</code></p>
</li>
<li>
<p><code inline="">GOOGLE_PLAY_SERVICE_ACCOUNT</code></p>
</li>
</ul>
<hr>
<h2>✨ Utilisation de l'IA</h2>
<ul>
<li>
<p>Vérifie la <strong>qualité et le contenu interdit</strong> des photos/vidéos</p>
</li>
<li>
<p>Suggère une <strong>meilleure description</strong></p>
</li>
<li>
<p>Génère une <strong>miniature avec prix + logo AfriKoin</strong></p>
</li>
<li>
<p>Peut créer des <strong>illustrations génériques</strong> (ex: “chaussures homme 44”)</p>
</li>
</ul>
<hr>
<h2>🔒 Sécurité &amp; confidentialité</h2>
<ul>
<li>
<p>Toutes les données utilisateur sont <strong>chiffrées et protégées</strong> via Supabase</p>
</li>
<li>
<p>Un lien permet de demander <strong>la suppression de compte et données personnelles</strong></p>
</li>
<li>
<p>Les annonces sont <strong>modérées automatiquement</strong> avant publication</p>
</li>
</ul>
<hr>
<h2>📄 Pages utiles du Wiki</h2>
<ul>
<li>
<p><a href="https://github.com/moussebathily/afrikoin-app/wiki/Publier-une-annonce">Comment publier une annonce</a></p>
</li>
<li>
<p><a href="https://github.com/moussebathily/afrikoin-app/wiki/Paiement-s%C3%A9curis%C3%A9">Cycle de paiement sécurisé</a></p>
</li>
<li>
<p><a href="https://github.com/moussebathily/afrikoin-app/wiki/Multilingue-et-r%C3%A9gions">Gestion des langues</a></p>
</li>
<li>
<p><a href="https://github.com/moussebathily/afrikoin-app/wiki/Intelligence-Artificielle">Utilisation de l’IA</a></p>
</li>
<li>
<p><a href="https://github.com/moussebathily/afrikoin-app/wiki/Installation-locale">Installation développeur</a></p>
</li>
</ul>
<hr>
<h2>🤝 Contribuer</h2>
<p>Les PR (pull requests) sont bienvenues ! Merci de suivre :</p>
<ul>
<li>
<p>Le format de commit <code inline="">Conventional Commits</code></p>
</li>
<li>
<p>Les workflows automatiques configurés dans <code inline="">.github/workflows</code></p>
</li>
</ul>
<blockquote>
<p>Ce projet est maintenu par <strong>Moussé Bathily</strong> 🇲🇱 – Contact : <a href="mailto:moussebathily24@gmail.com">moussebathily24@gmail.com</a></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 🌍 AfriKoin App – Wiki Officiel

Bienvenue sur le Wiki officiel de l'application **AfriKoin**, la plateforme panafricaine d'annonces avec intelligence artificielle intégrée, paiement sécurisé, et suivi colis !

---

## 📱 À propos d'AfriKoin

AfriKoin est une application mobile et web qui permet de :

* Poster et consulter des **annonces** locales dans toute l'Afrique
* Profiter de la **modération IA** des images, vidéos et descriptions
* Effectuer des **paiements sécurisés avec escrow** (Orange Money, Wave, Stripe...)
* Suivre son **colis avec confirmation client**

Disponible en plusieurs langues (Français, Anglais, Arabe, etc.) avec détection automatique de la région 🌍

---

## 🚀 Fonctionnalités principales

| Fonction                  | Description                                                                     |
| ------------------------- | ------------------------------------------------------------------------------- |
| 🔍 Recherche intelligente | Filtres dynamiques, géolocalisation, IA de recommandation                       |
| 📦 Suivi colis            | Interface pour suivre l'envoi + bouton de confirmation client                   |
| 🤖 IA intégrée            | Suggestions avant publication, génération de miniatures, modération automatique |
| 🛡️ Paiement sécurisé     | Système escrow + historique des paiements sécurisés                             |
| 📸 Générateur d'images IA | Si l'image est manquante, l'IA peut proposer une illustration stylisée          |
| 🌐 Multilingue            | Traduction automatique des annonces selon la langue du téléphone                |

---

## 🛠️ Développement

### Technologies principales

* **React Native + Expo** pour le mobile
* **Next.js + Tailwind** pour le site web
* **Supabase** (authentification, base de données, stockage)
* **EAS Build + GitHub Actions** pour les builds Android `.aab`

---

## 📦 Publication & CI/CD

### CI/CD GitHub Actions :

* `build-deploy-with-changelog.yml` → build Android + changelog + tag Git
* `build-staging.yml` → build APK test (preview)
* `.eas.json` contient les profils `production` & `preview`

### Secrets nécessaires :

* `EAS_TOKEN`
* `GOOGLE_PLAY_SERVICE_ACCOUNT`

---

## ✨ Utilisation de l'IA

* Vérifie la **qualité et le contenu interdit** des photos/vidéos
* Suggère une **meilleure description**
* Génère une **miniature avec prix + logo AfriKoin**
* Peut créer des **illustrations génériques** (ex: “chaussures homme 44”)

---

## 🔒 Sécurité & confidentialité

* Toutes les données utilisateur sont **chiffrées et protégées** via Supabase
* Un lien permet de demander **la suppression de compte et données personnelles**
* Les annonces sont **modérées automatiquement** avant publication

---

## 📄 Pages utiles du Wiki

* [[Comment publier une annonce](https://github.com/moussebathily/afrikoin-app/wiki/Publier-une-annonce)](https://github.com/moussebathily/afrikoin-app/wiki/Publier-une-annonce)
* [[Cycle de paiement sécurisé](https://github.com/moussebathily/afrikoin-app/wiki/Paiement-s%C3%A9curis%C3%A9)](https://github.com/moussebathily/afrikoin-app/wiki/Paiement-s%C3%A9curis%C3%A9)
* [[Gestion des langues](https://github.com/moussebathily/afrikoin-app/wiki/Multilingue-et-r%C3%A9gions)](https://github.com/moussebathily/afrikoin-app/wiki/Multilingue-et-r%C3%A9gions)
* [[Utilisation de l’IA](https://github.com/moussebathily/afrikoin-app/wiki/Intelligence-Artificielle)](https://github.com/moussebathily/afrikoin-app/wiki/Intelligence-Artificielle)
* [[Installation développeur](https://github.com/moussebathily/afrikoin-app/wiki/Installation-locale)](https://github.com/moussebathily/afrikoin-app/wiki/Installation-locale)

---

## 🤝 Contribuer

Les PR (pull requests) sont bienvenues ! Merci de suivre :

* Le format de commit `Conventional Commits`
* Les workflows automatiques configurés dans `.github/workflows`

> Ce projet est maintenu par **Moussé Bathily** 🇲🇱 – Contact : [[moussebathily24@gmail.com](mailto:moussebathily24@gmail.com)](mailto:moussebathily24@gmail.com)
