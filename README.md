# homelab

## Détection de secrets avant commit

Installer [pre-commit](https://pre-commit.com/#install), puis activer le hook dans ce dépôt :

```sh
pre-commit install
```

Gitleaks analysera automatiquement les changements indexés à chaque commit. Les secrets détectés sont masqués dans le résultat du scan.