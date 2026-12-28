# Winners Network Academy : landing page Digital Marketing

React, TypeScript, Tailwind CSS v4, Lucide, Vite.

```
npm install
npm run dev      # développement
npm run build    # version de production dans dist/
```

## Où modifier quoi

| Quoi | Où |
| --- | --- |
| Tous les textes, `[DURÉE]`, `[DATES]`, `[LIEU]`, `[PROGRAMME]`, carte | `src/content/content.ts` |
| Couleurs, polices, rayons | bloc `@theme` de `src/index.css` |
| Photos | fichiers dans `public/images/`, puis `src: '/images/…'` dans `content.ts` |
| Envoi du formulaire | `src/services/registration.ts` |

Photos : WebP, hero en 4:5 (environ 1000 × 1250 px), les deux autres en 3:2 (environ 1400 × 933 px).

## Inscriptions dans Google Sheets

Le formulaire envoie `prenom`, `nom`, `email`, `telephone`, `objectif` et `situation` à l'application Web Apps Script définie par `FORM_ENDPOINT` dans `src/services/registration.ts`.

L'envoi est en `no-cors` : la page sait que la requête est partie, mais pas si la ligne a été enregistrée. En cas de doute, regarde la feuille ou Apps Script > Exécutions.
