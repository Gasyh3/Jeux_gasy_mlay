# Conventions de l'application

1. **Français.** La documentation, les commentaires, l'interface et les rapports sont en français.
2. **Git en lecture seule.** Loïc fait les commits et gère les branches.
   - Commandes permises : `git status`, `git diff`, `git log`, `git show`, `git ls-files`, `git check-ignore`, `git rev-parse`, `git branch --show-current`, `git show-ref`, `git config --get`.
   - Commandes interdites : `git add`, `commit`, `rm`, `mv`, `checkout`, `switch`, `restore`, `stash`, `reset`, `merge`, `rebase`, `push`, `tag`.
3. **Une étape à la fois.** On ne prend aucune avance sur l'étape suivante.
4. **Preuves collées.** Chaque critère d'acceptation est accompagné de la sortie de commande qui le prouve.
5. **Rapport complet.** Chaque étape produit `docs/rapports/<ÉTAPE>.md`, selon le contenu fixé dans [rapports/README.md](rapports/README.md).
6. **Journal.** Chaque étape ajoute une entrée dans [JOURNAL_APP.md](JOURNAL_APP.md), la plus récente en haut.
7. **Aucun secret.** Ni clé, ni mot de passe, ni jeton dans le dépôt. Les valeurs locales vont dans `.env`, ignoré par Git ; `.env.example` ne contient que des noms de variables.
8. **Node 24.** La version est fixée dans `.nvmrc`.
