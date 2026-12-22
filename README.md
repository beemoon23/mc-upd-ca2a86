# mc-upd

Canal de atualização de um app Android pessoal.

- `version.json` — versão mais recente disponível
- `meu-ciclo.apk` — pacote da versão atual

Para publicar uma atualização: substituir `meu-ciclo.apk` pelo APK novo
(mesma chave de assinatura) e atualizar `version.json` com o novo
`versionCode`, `versionName`, `sha256` e notas da versão.
