# DM Store — aplicativos em desenvolvimento (beta)

Loja dos aplicativos em desenvolvimento, com conexão pronta: não precisa
de chave, conta nem configuração. O catálogo é assinado e cada
aplicativo só instala depois de conferir hash, pacote, versão e
certificado.

Este é o canal **público de beta/testadores**: binários oficiais em
desenvolvimento para baixar, testar e dar feedback. Aplicativos
comerciais futuros serão distribuídos por canal privado, mediante
convite ou licença própria. O código-fonte não é publicado aqui —
repositório público não significa código aberto nem software livre.

**Ao baixar ou instalar, você aceita os [Termos de uso beta](TERMOS-BETA.md)**:
uso pessoal para teste, sem garantia, e proibição de redistribuir,
reempacotar, clonar ou trocar o nome dos aplicativos. DM Tech e
DM Store são marcas do titular.

## Para testar (4 passos)

1. **Baixar** — toque no link da DM Store (`dm-store.apk`, na release
   mais recente deste repositório) e baixe o arquivo.
2. **Permitir instalar** — quando o Android perguntar, autorize o
   navegador a instalar aplicativos e confirme a instalação da DM Store.
3. **Abrir** — abra a DM Store; ela já vem conectada ao repositório
   público assinado. Escolha um aplicativo e toque em Instalar
   (o Android pode pedir para autorizar a DM Store a instalar apps).
4. **Atualizar** — quando houver versão nova, a DM Store avisa por
   notificação, inclusive dela mesma: abra, entre em Atualizações e
   toque em Atualizar.

Versões beta, em desenvolvimento: podem mudar rápido e ter falhas.
Feedback pela caixa de feedback da própria DM Store.

## Verificar a origem (opcional)

A DM Store já confere tudo automaticamente. Para conferir manualmente,
a assinatura do catálogo (`catalogo.json.sig`, ECDSA P-256/SHA-256) se
verifica com a `chave-publica.b64` publicada aqui, e o SHA-256 de cada
APK deve bater com o campo `sha256` do aplicativo em `catalogo.json`.
Comandos passo a passo nos [Termos de uso beta](TERMOS-BETA.md#6-como-verificar-que-é-o-binário-oficial).
Se a assinatura não verificar ou o hash divergir, não instale.
