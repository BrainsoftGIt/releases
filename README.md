# Brainsoft Releases

Repositório **público** apenas para publicar *releases* de binários dos produtos Brainsoft
(não contém código-fonte). Serve vários projetos; cada projeto tem as suas tags.

## Convenção

| Item | Formato | Exemplo |
|---|---|---|
| Tag | `<projeto>-v<versão>` | `flowcore-win32-v1.4.0` |
| Pacote | `<projeto>-<versão>-<plataforma>.zip` | `flowcore-win32-1.4.0-windows-amd64.zip` |
| Somas | `SHA256SUMS` (`<sha256>  <ficheiro>`) | |

- `<versão>` são números separados por pontos (`1.4.0`, `1.4.0.2`); comparados numericamente.
- Releases em *draft* ou *pre-release* são ignoradas pelos atualizadores.
- Uma release **nunca é sobrescrita**: corrige-se publicando uma versão maior.
- O pacote contém caminhos relativos à pasta de instalação (`bin/`, `main.exe`, `version.json`, …).

## Projetos

| Projeto | Plataforma | Publicado por |
|---|---|---|
| `flowcore-win32` | `windows-amd64` | `scripts/build-windows.sh` (usa `scripts/release-windows.sh`) em `BrainsoftGIt/flowcore-win32` |

## Adicionar um projeto
1. Escolha um `<projeto>` único e acrescente-o à tabela acima.
2. No build do projeto, gere o `.zip` e o `SHA256SUMS` e publique com
   `gh release create <projeto>-v<versão> <zip> SHA256SUMS --repo BrainsoftGIt/releases`.
3. O cliente de atualização consulta `GET /repos/BrainsoftGIt/releases/releases`, filtra pelo prefixo `<projeto>-v`,
   escolhe a maior versão e valida o `.zip` contra o `SHA256SUMS` da mesma release.

O `SHA256SUMS` protege contra corrupção no download; não substitui assinatura de código.
