# Publicação npm com OIDC

O workflow `.github/workflows/publish.yml` valida PRs e a branch `main`. A execução manual (`workflow_dispatch`) somente valida; não publica.

## Configuração inicial

1. Habilitar GitHub Actions em `mercadopago/sdk-react`, permitindo as quatro actions oficiais e seus SHAs declarados no workflow. Usar runners hospedados pelo GitHub.
2. Quando uma nova versão estiver pronta, entrar no npm com o acesso governado e abrir **@mercadopago/sdk-react → Settings → Trusted publishing**. Cadastrar GitHub Actions com organização `mercadopago`, repositório `sdk-react`, arquivo `publish.yml`, sem ambiente. Habilitar **Allow npm publish**. Não é necessário adicionar `NPM_TOKEN` ou outro segredo de publicação.
3. Realizar a primeira publicação bem-sucedida em até dois dias do cadastro; caso contrário, recriar a configuração expirada. Após comprovar o OIDC, revisar os consumidores de credenciais antigas antes de revogá-las e configurar o pacote para exigir 2FA e não aceitar tokens tradicionais.

Essa configuração é específica deste pacote. Não altera os mirrors Android/iOS nem o deploy do SDK JS no Fury.

## Release

1. Revisar e integrar o PR de versão em `main`, mantendo `package.json` e `package-lock.json` consistentes.
2. Criar uma GitHub Release com tag `v<versão>` no commit aprovado de `main`. A versão precisa ser inédita no npm. Para versões com sufixo, marcar a Release como prerelease.
3. Publicar a GitHub Release dispara o fluxo inteiro: instalação pelo lockfile, testes, build ESM/CJS, inspeção do pacote, transferência do artefato validado para o job publicador e publicação OIDC. Não há aprovação humana adicional de deployment. Releases estáveis usam `latest`; prereleases usam `next`.

Somente o job publicador recebe `id-token: write`. PRs não recebem essa permissão. As actions são fixadas por SHA, sem cache de dependências e sem persistência da credencial de checkout. O job publicador não instala dependências do projeto nem executa seus scripts; publica exatamente o tarball validado.

O pacote é construído a partir de `dist/`, porque suas entradas são `cjs/index.js`, `esm/index.js` e `esm/index.d.ts`. Publicar a raiz do repositório quebraria essas entradas.

O workflow confirma que a tag corresponde à versão, que o commit pertence ao histórico de `main` e que a versão ainda não existe. A origem dos tags de release deve permanecer sob controle dos mantenedores. A configuração npm confia no workflow inteiro; preservar revisão das alterações deste arquivo e as proteções existentes da branch.

## Resultado e recuperação

O job registra a integridade SHA-512 do tarball, exige a mesma integridade no registry e verifica a presença de proveniência. Os artefatos de release ficam disponíveis no run por três dias.

Builds, testes e `npm pack` validam o artefato, mas não comprovam a autorização OIDC. A comprovação exige uma publicação real, sem token npm de escrita no job.

Se uma publicação falhar ou a confirmação posterior demorar, consultar primeiro a versão no registry. **Não incrementar nem republicar automaticamente.** Se a versão já existir, o workflow interrompe o novo envio; conferir integridade e proveniência no run original. Se ela não existir, corrigir a configuração e reexecutar o fluxo original da Release. Uma execução manual pelo botão Run workflow continua sendo somente validação.

A GitHub Release passa a existir antes da publicação npm. Em caso de falha, acompanhar o run e corrigir a publicação antes do comunicado aos integradores.

Referência: [Trusted publishing for npm packages](https://docs.npmjs.com/trusted-publishers).
