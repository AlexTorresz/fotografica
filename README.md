# Fotográfica Digital · Site

Landing page da **Fotográfica Digital**, que vende kits de etiquetas escolares personalizadas, cadernos e papelaria infantil.

O site é uma página estática: só HTML, CSS e JavaScript num único `index.html`, sem backend, sem banco de dados e sem etapa de build.

## O que o site faz

- Apresenta a marca, uma galeria de criações e o passo a passo de como funciona o pedido.
- Mostra os **kits de etiquetas** (Kit Foco, Kit Revelação e Kit Panorâmico), as **folhas avulsas** (Traço, Material e Mix) e a **papelaria** (cadernos personalizados, tabuada, tabela periódica e planner semanal).
- Tem um **carrinho** ("Minha lista") em que o cliente junta os itens e vê o total. O carrinho fica salvo no próprio navegador (`localStorage`), então não se perde ao recarregar a página.
- Coleta os **dados para personalização** (nome da criança, tema etc.).
- Fecha o pedido pelo **WhatsApp**: o site monta a mensagem com os itens, o total e os dados de personalização e abre uma conversa com o número **(85) 9.8807-1771**. Nenhum pagamento acontece no site.

## Estrutura

```
index.html        a página inteira (HTML, CSS e JavaScript)
img/              fotos, logos e ícone usados no site
versoes/          versões anteriores da página, guardadas como referência
```

Os preços, os kits e os produtos ficam no JavaScript no fim do `index.html`. Para mudar um preço ou um item, edite os objetos com `name:` e `price:` ali.

As fontes (Baloo 2 e Nunito) vêm do Google Fonts, então a página precisa de internet para aparecer com a tipografia certa.

## Como abrir no computador

Basta dar dois cliques no `index.html` para abrir no navegador.

Se preferir um servidor local (útil para testar como no site publicado), rode um destes comandos dentro da pasta e abra `http://localhost:8000`:

```
python -m http.server 8000
```

```
npx serve .
```

## Como hospedar

Como o site é estático, qualquer hospedagem de arquivos serve. Algumas opções gratuitas:

- **GitHub Pages:** no repositório, vá em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)` e salve. Em alguns minutos o site fica em `https://alextorresz.github.io/fotografica/`.
- **Netlify** ou **Vercel:** importe este repositório e publique sem comando de build, usando a raiz como pasta de publicação.
- **Hospedagem comum (cPanel, FTP):** envie o `index.html` e a pasta `img/` para a pasta pública do domínio.

Para usar um domínio próprio, configure-o no painel da hospedagem escolhida.

## Atualizar o número do WhatsApp

O número fica na constante `WA` no JavaScript do `index.html` e também em um link fixo da página. Para trocar, procure por `5585988071771` e substitua todas as ocorrências pelo novo número com DDI e DDD, só os dígitos. Se o número também aparecer escrito no texto da página, atualize ali.
