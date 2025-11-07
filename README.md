# Test Buildah App

Petit exemple de déploiement automatique avec **Buildah** et **GitHub Actions**.

##  Commandes locales

Construire et exécuter localement :

```bash
buildah bud -t test-buildah-app .
podman run -p 8080:80 test-buildah-app
