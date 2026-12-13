# 🗂️ J'ai récupéré mes 18 700 prompts Midjourney en 10 secondes — voici la méthode que personne ne documente correctement

*Par ICHKA Studio*

---

## Le problème que tout le monde rencontre

Tu as des centaines — voire des milliers — de prompts Midjourney qui dorment dans ton historique. Ton meilleur travail, tes formules qui marchent, tes paramètres affinés sur des mois.

Et un jour tu veux **tout récupérer**. Pour archiver, analyser, réutiliser, construire une base de données, entraîner un workflow.

Tu cherches un bouton « Exporter ».

Il n'existe pas.

Midjourney n'offre **aucun export officiel** de l'historique des prompts. Zéro. Et c'est là que commence la galère, parce que toutes les solutions que tu vas trouver en cherchant sont… mortes.

---

## Pourquoi toutes les méthodes « recommandées » échouent en 2026

J'ai perdu **2 heures** à essayer les solutions que tout le monde recommande. Voici pourquoi aucune ne marche aujourd'hui :

**❌ L'extension Chrome « Midjourney Archive Downloader »**
La plus citée sur les forums. Sauf qu'elle dépend de `legacy.midjourney.com`, un domaine qui **n'existe plus** en 2026. Résultat : elle reste bloquée sur `[0/X]` et ne télécharge jamais rien.

**❌ Le script Python `soxofaan/midjourney-archiver`**
Le repo GitHub de référence pour les plus techniques. Mais son auteur l'a **archivé le 30 juin 2025**. Plus aucune maintenance, plus à jour avec l'infrastructure actuelle de Midjourney.

**❌ Le scraping du DOM via la console**
L'idée naturelle : ouvrir F12 et récupérer les prompts directement dans la page. Sauf que Midjourney utilise la **virtualisation** — seuls ~4 prompts sont réellement présents dans le DOM à un instant T. Le reste n'existe pas tant que tu ne scrolles pas.

> Test rapide pour le constater :
> ```javascript
> document.querySelectorAll('span.relative').length
> // → renvoie 4. Pas 18 700. Quatre.
> ```

**Conclusion :** scraper la page est une impasse. Il faut parler directement à **l'API interne** de Midjourney — la même que le site utilise pour t'afficher tes images.

---

## Exporter ton historique en deux temps

Le script récupère les données dans l’onglet. Ensuite, tu demandes le téléchargement avec `downloadMJ()`. Tu peux ainsi redemander les fichiers sans relancer la collecte.

> Cette méthode utilise une interface interne susceptible de changer. [Midjourney interdit les automatisations non autorisées](https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines). Utilise ce script uniquement avec leur autorisation et sur ton propre compte. Ne partage jamais tes cookies, tes en-têtes de session ou ton export brut.

### 1. Trouver ton identifiant

1. Ouvre [Midjourney Alpha](https://alpha.midjourney.com/create) avec ton compte.
2. Appuie sur **F12** et ouvre **Network** (Réseau). Sélectionne **Fetch/XHR**, recharge la page et fais défiler tes créations.
3. Filtre la liste avec `imagine?user_id=`. Dans la requête correspondante, ouvre **Payload** puis **Query String Parameters**, ou consulte l’URL sous **Headers**.
4. Copie uniquement la valeur de `user_id`, entre `user_id=` et le premier `&`. Un identifiant de génération ne convient pas.

### 2. Récupérer les données

Copie le script dans un éditeur de texte. **À la deuxième ligne**, remplace `REMPLACER_PAR_TON_USER_ID` par ton identifiant en gardant les apostrophes. Lis le code avant de l’exécuter. Colle ensuite le bloc complet dans l’onglet **Console** de la même page Midjourney et valide avec **Entrée**.

```javascript
(async () => {
  const USER_ID = 'REMPLACER_PAR_TON_USER_ID';
  if (!USER_ID.trim() || USER_ID.startsWith('REMPLACER')) {
    throw Error('Remplace le USER_ID entre les apostrophes de la deuxième ligne.');
  }
  if (location.origin !== 'https://alpha.midjourney.com') {
    throw Error('Ouvre alpha.midjourney.com avec ton compte.');
  }
  if (window.ichkaEnCours) throw Error('Un export est déjà en cours.');
  window.ichkaEnCours = true;
  try {
    const allJobs = [];
    let cursor = null;
    window.mjJobs = allJobs;
    window.downloadMJ = () => console.warn('Export incomplet. Attends la fin ou vérifie les erreurs.');

    for (let page = 1; ; page++) {
      const url = `https://alpha.midjourney.com/api/imagine?user_id=${encodeURIComponent(USER_ID.trim())}&page_size=10000${cursor ? `&cursor=${encodeURIComponent(cursor)}` : ''}`;
      const response = await fetch(url, {
        headers: {
          "accept": "*/*",
          "content-type": "application/json",
          "x-csrf-protection": "1"
        },
        method: "GET",
        credentials: "include"
      });
      if (!response.ok) throw Error(`Erreur HTTP ${response.status}`);
      const data = await response.json();
      const jobs = data.data;
      if (!Array.isArray(jobs) || (!jobs.length && data.cursor)) {
        throw Error('Réponse inattendue.');
      }
      allJobs.push(...jobs);
      console.log(`Page ${page} → ${jobs.length} jobs (total : ${allJobs.length})`);
      if (!data.cursor) break;
      if (page >= 20 || cursor === data.cursor) throw Error('Pagination interrompue.');
      cursor = data.cursor;
      await new Promise(r => setTimeout(r, 500));
    }
    if (!allJobs.length) throw Error('Aucun job disponible.');

    const dateString = new Date().toISOString().split('T')[0];
    const downloadFile = (content, filename, type) => {
      const blob = new Blob([content], {type});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 60000);
    };
    window.downloadMJ = (format = 'both') => {
      if (!['both', 'json', 'txt'].includes(format)) {
        return console.error("Utilise downloadMJ(), downloadMJ('json') ou downloadMJ('txt').");
      }
      if (format !== 'txt') {
        downloadFile(JSON.stringify(allJobs, null, 2),
          `midjourney_FULL_${dateString}.json`, 'application/json');
      }
      const saveText = () => {
        const txtContent = allJobs.map((job, i) => {
          const prompt = job.full_command || '(prompt non trouvé)';
          const date = job.enqueue_time || '';
          return `[${i + 1}] ${date}\n${prompt}`;
        }).join('\n\n---\n\n');
        downloadFile(txtContent, `midjourney_PROMPTS_${dateString}.txt`, 'text/plain;charset=utf-8');
      };
      if (format === 'both') setTimeout(saveText, 1000);
      if (format === 'txt') saveText();
      console.log('Téléchargement demandé. Vérifie les téléchargements du navigateur.');
    };
    console.log(`✅ ${allJobs.length} jobs récupérés et conservés dans window.mjJobs`);
    console.log('Pour télécharger, exécute downloadMJ()');
  } catch (error) {
    console.error('Export incomplet. Aucun fichier complet disponible.', error);
  } finally {
    window.ichkaEnCours = false;
  }
})();
```

### 3. Télécharger les deux fichiers

Attends le message **« Pour télécharger, exécute downloadMJ() »**. Garde le même onglet ouvert, sans le recharger. Dans la console, saisis cette commande et appuie sur **Entrée**.

```javascript
downloadMJ()
```

Vérifie les téléchargements avec **Ctrl + J**. Le JSON contient les données des générations. Le TXT rassemble les prompts datés. Les images elles-mêmes restent sur Midjourney.

| Fichier manquant | Commande à relancer dans le même onglet |
| --- | --- |
| TXT uniquement | `downloadMJ('txt')` |
| JSON uniquement | `downloadMJ('json')` |
| Les deux | `downloadMJ()` |

Le script demande jusqu’à 10 000 générations par page, avec une pause de 500 ms entre les pages. En cas d’erreur ou si des pages restent à récupérer après 20 requêtes, il signale un export incomplet. Les données en mémoire disparaissent au rechargement de la page.

---

## Ce que tu récupères pour chaque image

Le JSON est une mine. Pour chaque job, tu obtiens notamment :

- `full_command` → **le prompt complet**, avec tous tes paramètres (`--ar`, `--chaos`, `--stylize`, `--v`, `--profile`…)
- `enqueue_time` → la **date**
- `id`, `job_type`, `batch_size`, `width`, `height`
- `rating`, `published`, `shown`
- `user_hash`, `template`, `personalization_codes`

Autrement dit : de quoi reconstruire l'intégralité de ta pratique, l'analyser, ou la transformer en base de données exploitable.

---

## Le résultat

- **18 700 prompts** récupérés.
- **~10 secondes** d'exécution.
- À comparer aux **2 heures** d'essais ratés avec les méthodes obsolètes.

Ces chiffres correspondent à mon essai. La durée varie selon ton historique et le temps de réponse du service.

---

## Pourquoi c'est important

Tes prompts, c'est ton travail. Ta signature. Des mois d'itérations. Ne pas pouvoir les exporter, c'est accepter qu'ils restent prisonniers d'une interface. Cette méthode te rend la main sur **tes propres données**.

---

**Tu testes des outils, des workflows et des méthodes pour créateurs IA ?**
C'est exactement ce qu'on documente chez **ICHKA Studio** — générateurs de prompts, workflows génératifs et techniques concrètes, sans bullshit.

👉 Suis ICHKA Studio pour la suite.

