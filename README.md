# Ifoot — App de delivery de hambúrgueres

Aplicativo mobile de delivery de hambúrgueres (projeto de faculdade), feito com **Ionic + Angular + Capacitor** e autenticação com **Firebase**. O usuário navega pelo cardápio, favorita itens, monta o carrinho e finaliza o pedido com pagamento via Pix ou cartão.

> **Sem demo web:** este é um app mobile, não há versão para navegador nem GitHub Pages. O APK gerado na época do projeto está no repositório (ver abaixo).

## Captura de tela

Tela de login do app (build local a partir do código do repositório):

![Tela de login do Ifoot](docs/screenshots/01-tela-de-login.png)

> O catálogo fica atrás do login: ao abrir o app, a primeira tela é a de autenticação, e sem uma conta válida no projeto Firebase configurado não dá para avançar para o catálogo. Por isso não há captura do catálogo aqui — as imagens dos produtos, aliás, não estão no repositório (ver "Limitações").

## O que o app faz

- **Login e cadastro** com e-mail e senha ou com a conta Google (Firebase Authentication).
- **Catálogo** de hambúrgueres em abas: Combos, Sliders e Clássicos — ex.: Combo Clássico (R$ 29,99), Combo Duplo Bacon (R$ 34,99) e Combo Vegetariano (R$ 27,99).
- **Detalhe do item**, com descrição, preço e avaliação.
- **Favoritos**: salvar itens para pedir depois.
- **Carrinho** com quantidades e total do pedido.
- **Pagamento** com Pix ou cartão, e **busca de endereço por CEP** (ViaCEP).
- **Perfil** do usuário logado, com logout.

## Tecnologias

- Ionic 8 + Angular 18 + Capacitor 6 (TypeScript)
- Firebase Authentication (`@angular/fire` + `firebase` 10)
- Ionic Storage (favoritos e sessão salvos no aparelho)
- RxJS, Karma/Jasmine (testes)

## APK

O APK gerado durante o projeto está versionado no repositório:

**[`ifoot-main/Ifoot.apk`](ifoot-main/Ifoot.apk)** (aprox. 5,2 MB)

Baixe o arquivo e instale no Android (é preciso permitir a instalação de fontes desconhecidas). O APK é da época do projeto e não foi testado novamente para este README — pode estar desatualizado em relação ao código atual.

O repositório também inclui o **[Relatório de Projeto Mobile (PDF)](ifoot-main/Relatório%20de%20Projeto%20Mobile.pdf)** com a documentação do trabalho.

## Como rodar localmente

Pré-requisitos: Node.js 18+ e npm.

```bash
git clone https://github.com/math4ez/ifoot.git
cd ifoot/ifoot-main
npm install
npm start          # ou: npx ionic serve
# abre o app em http://localhost:8100
```

Para gerar o APK é preciso do Android Studio e do SDK Android:

```bash
npx cap add android   # o projeto ainda não inclui a pasta android/
npx cap sync
npx cap open android  # abre no Android Studio para compilar
```

> O login com Google e com e-mail/senha depende do projeto Firebase configurado em `src/environments/environment.ts`. Sem as credenciais desse projeto, o login não funciona — o catálogo, por outro lado, é fixo no código e funciona sem backend.

## Estrutura de arquivos

```text
ifoot/
└── ifoot-main/                  # Raiz do projeto Ionic/Angular
    ├── Ifoot.apk                # APK gerado na época do projeto
    ├── Relatório de Projeto Mobile.pdf
    ├── package.json
    ├── capacitor.config.ts
    └── src/app/
        ├── tab1/                # Catálogo (Combos, Sliders, Clássicos)
        ├── tab2/                # Favoritos
        ├── tab3/                # Carrinho
        ├── tab4/                # Perfil
        ├── tabs/                # Navegação por abas
        ├── pages/
        │   ├── login/           # Login com e-mail/senha e Google
        │   ├── cadastro/        # Criação de conta
        │   ├── item-detail/     # Detalhe do item
        │   └── payment/         # Pagamento (Pix/cartão) e endereço por CEP
        └── services/
            ├── delivery.service.ts    # Cardápio (fixo no código)
            ├── cart.service.ts        # Carrinho
            ├── favorites.service.ts   # Favoritos
            ├── cep.service.ts         # Busca de endereço por CEP (ViaCEP)
            └── firebase.service.ts    # Autenticação com Firebase
```

## Limitações e observações

- **O cardápio é fixo no código** (`delivery.service.ts`): não há painel administrativo nem API de restaurante.
- **O pedido não vai para nenhum restaurante de verdade**: não há backend de pedidos, pagamento real nem entrega — é um protótipo funcional de faculdade.
- **As imagens dos produtos** (`image1.jpg`, `image2.jpg` etc., referenciadas no catálogo) **não estão no repositório** — só o logotipo e o favicon estão em `src/assets/`. Sem elas, os itens aparecem sem foto.
- O projeto **não inclui a pasta `android/`** gerada pelo Capacitor; para compilar um APK novo é preciso rodar `npx cap add android` e configurar o Android Studio.
- O nome do app no `package.json` e no README original é apenas "ifoot" / "An Ionic project" — não há descrição própria no projeto.

## Autor

[Matheus Brasil](https://github.com/math4ez)

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
