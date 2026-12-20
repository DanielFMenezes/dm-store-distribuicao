# Termos de uso beta — DM Store e aplicativos DM Tech

**Versão 1 · 2026-12-20 · Titular: Daniel Ferreira de Menezes (DM Tech)**

Ao baixar, instalar ou usar a DM Store ou qualquer aplicativo publicado
neste repositório, você aceita estes termos. Se não concordar, não
instale nem use os aplicativos.

## 1. O que é esta faixa pública

Este repositório é o canal **público de beta/testadores** da DM Store:
binários oficiais em desenvolvimento, catálogo assinado e notas de
versão. Aplicativos comerciais futuros serão distribuídos por canal
privado, mediante convite ou licença própria — estes termos não
concedem nenhum direito de uso comercial, revenda ou implantação em
empresa.

O código-fonte **não** está incluído neste repositório e não é
publicado aqui. Repositório público não significa código aberto nem
software livre: todos os direitos são reservados ao titular
(Lei nº 9.609/1998 e Lei nº 9.610/1998).

## 2. Uso permitido

Você recebe uma licença pessoal, não exclusiva, intransferível e
revogável para baixar, instalar e usar os aplicativos desta faixa
beta, nos seus próprios aparelhos, para teste e avaliação, e para
enviar feedback pelos canais indicados (caixa de feedback da própria
DM Store).

## 3. Sem garantia

Versões beta são fornecidas **"como estão"**, sem garantia de
funcionamento, disponibilidade, compatibilidade ou adequação a
qualquer finalidade. Elas podem mudar rápido, ter falhas, perder
dados ou ser descontinuadas a qualquer momento, sem aviso. Faça
backup do que for importante e não dependa de um aplicativo beta para
trabalho crítico. Não há compromisso de suporte, prazo de correção ou
continuidade. Na máxima extensão permitida pela lei, o titular não
responde por danos decorrentes do uso ou da impossibilidade de uso
destas versões beta.

## 4. O que não é permitido

- Redistribuir os aplicativos ou o catálogo: republicar, espelhar,
  hospedar em outro lugar, vender, alugar, emprestar ou sublicenciar,
  com ou sem cobrança.
- Reempacotar, modificar, reassinar ou criar clone/versão derivada
  dos aplicativos, inclusive trocando nome, ícone ou identidade
  visual para fazê-los parecer outro produto — ou o produto oficial.
- Remover ou alterar avisos de autoria, marca ou estes termos.
- Contornar a verificação de assinatura/hash do catálogo ou dos
  aplicativos, ou fazer a DM Store aceitar catálogo de outra origem
  como se fosse o oficial.
- Usar os aplicativos para violar a lei ou direitos de terceiros.

Análise de segurança de boa-fé no seu próprio aparelho, para reportar
uma falha ao titular, é bem-vinda — desde que sem redistribuir o
aplicativo nem explorar a falha contra terceiros. Direitos que a lei
garante expressamente (por exemplo, interoperabilidade nos termos
legais) não são afastados por estes termos.

## 5. Marca e propriedade

DM Tech, DM Store, os nomes e ícones dos aplicativos e todo o
conteúdo publicado pertencem ao titular. Estes termos não transferem
nenhum direito sobre marca, nome, ícone ou conteúdo, nem autorizam
uso que sugira endosso, parceria ou origem oficial fora deste canal.

## 6. Como verificar que é o binário oficial

Baixe somente deste repositório
(`DanielFMenezes/dm-store-distribuicao`). A DM Store já confere
automaticamente hash, pacote, versão e certificado antes de instalar;
para conferir manualmente:

1. **Assinatura do catálogo** — `catalogo.json.sig` é uma assinatura
   ECDSA P-256 com SHA-256 sobre os bytes de `catalogo.json`, e
   `chave-publica.b64` é a chave pública correspondente (SPKI em
   base64). Com OpenSSL:

   ```sh
   base64 -d chave-publica.b64 > chave.der
   base64 -d catalogo.json.sig > assinatura.der
   openssl pkey -pubin -inform DER -in chave.der -out chave.pem
   openssl dgst -sha256 -verify chave.pem -signature assinatura.der catalogo.json
   # resultado esperado: Verified OK
   ```

2. **Hash do aplicativo** — o SHA-256 do APK baixado deve ser igual ao
   campo `sha256` do aplicativo em `catalogo.json`
   (`apps[].ultima.sha256`), e o certificado de assinatura do APK deve
   corresponder ao `certificado_sha256` publicado no mesmo lugar:

   ```sh
   sha256sum dm-store.apk
   ```

Se a assinatura não verificar ou o hash divergir, **não instale**:
o arquivo foi alterado ou não veio deste canal.

## 7. Mudanças e encerramento

Estes termos podem ser atualizados; vale a versão publicada neste
repositório. O titular pode encerrar a faixa beta, remover versões ou
revogar esta licença a qualquer momento. Encerrada a licença, o uso
deve cessar e os aplicativos devem ser desinstalados.
