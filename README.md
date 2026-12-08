# Frontend Challenges

Desafios de frontend que fiz entre 2020 e 2023, a maioria do [Frontend Mentor](https://www.frontendmentor.io/). Cada projeto fica numa pasta e é publicado no GitHub Pages.

- Todos são páginas estáticas: HTML, CSS e JavaScript, sem etapa de build.
- Cada pasta tem o histórico de commits do repositório original, importado com `git subtree`.
- A demo de cada projeto fica em `https://vanderleicatione.github.io/frontend-challenges/<pasta>/`.

## Projetos

| Projeto | Origem | Período | Demo | Código |
|---|---|---|---|---|
| Bikcraft (site de bicicletas personalizadas) | Estudo | 04/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/bikcraft/) | [bikcraft/](bikcraft/) |
| Wildbeast | Estudo | 04/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/wildbeast/) | [wildbeast/](wildbeast/) |
| Fylo landing page | Frontend Mentor | 04/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/flylo-landing-page/) | [flylo-landing-page/](flylo-landing-page/) |
| Huddle landing page | Frontend Mentor | 04/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/huddle-landing-page/) | [huddle-landing-page/](huddle-landing-page/) |
| Base Apparel coming soon | Frontend Mentor | 04–05/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/based-apparel/) | [based-apparel/](based-apparel/) |
| Pricing component with toggle | Frontend Mentor | 06/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/pricing-component/) | [pricing-component/](pricing-component/) |
| CashForce (landing page de e-book) | Estudo | 08/2020 | [abrir](https://vanderleicatione.github.io/frontend-challenges/cashforce/) | [cashforce/](cashforce/) |
| Project tracking intro | Frontend Mentor | 06/2020–01/2023 | [abrir](https://vanderleicatione.github.io/frontend-challenges/tracking-intro/) | [tracking-intro/](tracking-intro/) |
| Profile card component | Frontend Mentor | 01/2023 | [abrir](https://vanderleicatione.github.io/frontend-challenges/profile-card-component/) | [profile-card-component/](profile-card-component/) |
| QR code component | Frontend Mentor | 01/2023 | [abrir](https://vanderleicatione.github.io/frontend-challenges/qr-code-component/) | [qr-code-component/](qr-code-component/) |
| Insure landing page | Frontend Mentor | 01–02/2023 | [abrir](https://vanderleicatione.github.io/frontend-challenges/insure-landing-page/) | [insure-landing-page/](insure-landing-page/) |
| Expenses chart component | Frontend Mentor | 01–02/2023 | [abrir](https://vanderleicatione.github.io/frontend-challenges/expenses-chart-component/) | [expenses-chart-component/](expenses-chart-component/) |

## Pontos de atenção

1. **O formulário de contato do Bikcraft não funciona no GitHub Pages.** Ele depende de PHP (`enviar.php` com PHPMailer), que o Pages não executa. O resto do site funciona.
2. **O `enviar.php` do Bikcraft está sem senha de propósito.** A senha que existia no repositório original foi removida de todo o histórico antes da importação.
3. **O formulário do CashForce não envia nada.** O `<form>` não tem `action`; a página é só o layout da landing page.
4. **O Expenses chart carrega o Highcharts de uma CDN.** Sem internet, o gráfico não aparece.

## Estrutura

```text
.nojekyll                  o Pages serve os arquivos como estão, sem processar com Jekyll
README.md                  este índice
index.html                 página inicial do Pages com links para cada projeto
<pasta>/index.html         página de cada projeto (uma pasta por desafio)
```
