# 🛍️ Vitrine Virtual: front-end de e-commerce

Front-end de uma loja virtual com vitrine de produtos, carrinho de compras, login e cadastro, contato e página de confirmação do pedido. Feito com HTML e CSS puros, com foco em layout com Flexbox e na navegação entre páginas.

**🔗 [Ver demonstração online](https://inglid-sandeski.github.io/vitrine-virtual-ecommerce/)**

![Página inicial com os produtos em destaque](docs/index.jpg)

## 🖼️ Telas

| Carrinho e pagamento | Entrar ou cadastrar | Contato |
| --- | --- | --- |
| ![Carrinho](docs/carrinho.jpg) | ![Login e cadastro](docs/entreoucadastre.jpg) | ![Contato](docs/contato.jpg) |

## ✨ Funcionalidades

* **Vitrine** com 30 produtos em destaque, com imagem, nome, preço e botão de compra.
* **Carrinho** com lista de itens, seleção de quantidade, total e formulário de pagamento (cartão, boleto ou PIX).
* **Entrar ou cadastrar** com dois formulários lado a lado.
* **Contato** com formulário de mensagem.
* **Confirmação da compra** depois de finalizar o pedido.
* Campos obrigatórios validados pelo próprio HTML (`required`, `type="email"`).
* Imagens em **WebP**, um formato mais leve que JPG e PNG.

> É um projeto de front-end: não há back-end, então os formulários apenas navegam para a próxima página, sem salvar dados.

## 🛠️ Tecnologias

* HTML5 semântico (`header`, `nav`, `main`, `section`, `footer`)
* CSS3 com Flexbox, uma folha de estilo por página
* [Font Awesome](https://fontawesome.com) para os ícones

## 📂 Estrutura

```text
├── index.html             # vitrine de produtos
├── carrinho.html          # carrinho e pagamento
├── entreoucadastre.html   # login e cadastro
├── contato.html           # formulário de contato
├── obrigado.html          # confirmação da compra
├── *.css                  # um arquivo de estilo por página
├── Imagens/               # fotos dos produtos (WebP)
└── docs/                  # imagens usadas neste README
```

## ▶️ Como rodar

Não precisa instalar nada: abra o `index.html` no navegador ou acesse a [demonstração online](https://inglid-sandeski.github.io/vitrine-virtual-ecommerce/).

## 🔭 Próximos passos

* Usar JavaScript para adicionar e remover itens do carrinho e recalcular o total.
* Guardar o carrinho no `localStorage` para não perder os itens ao trocar de página.
* Criar uma página de detalhes do produto e uma busca.
* Melhorar a versão para celular com *media queries*.

## 👩‍💻 Autora

**Inglid Sandeski**, estudante de Sistemas de Informação na UNEMAT.
[Portfólio](https://inglid-sandeski.github.io) · [LinkedIn](https://www.linkedin.com/in/inglid-sandeski-1077861ba/) · [GitHub](https://github.com/inglid-sandeski)
