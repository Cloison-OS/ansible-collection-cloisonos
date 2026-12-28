# ansible-collection-cloisonos

Collection **Ansible `cloisonos.appliance`** : gestion d'une appliance CloisonOS par son API.

- **Phase** : MVP Flex, jalon J4b ([ligne du MVP](https://github.com/Cloison-OS/docs/blob/main/docs/mvp-flex.md)).
- **Référentiel** : l'API est le référentiel parent ; la collection n'utilise que les routes du [référentiel des routes](https://github.com/Cloison-OS/docs/blob/main/docs/architecture/api-routes.md) ([ADR-0038](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/ADR-0038-api-reference-contract-first.md)).
- **Exécution** : sur le poste de contrôle seulement. L'appliance n'a aucun interpréteur ([ADR-0012](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/ADR-0012-attack-surface-reduction.md)) : les modules appellent l'API, jamais l'appliance par SSH.
- **Authentification** ([ADR-0018](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/ADR-0018-authentication.md)) : session de l'opérateur ouverte par la CLI `cloison`, ou certificat client mTLS de 24 h d'un compte de service ; jamais de mot de passe, de code TOTP ni de jeton permanent dans la configuration.
- **Périmètre minimal du MVP** : module `info` (état, Enclaves, interfaces), modules `tunnel` et `nomad_client` ; désignation par nom ou par UUID ; modes `check` (validation à blanc de l'API) et `diff`.

## État

Dépôt initialisé ; pas encore de code.

## Licence

[BSD-2-Clause](LICENSE).
