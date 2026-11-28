# AfroElo

> **Cultura que conecta, potência que circula.**
> Ecossistema de cultura e economia negra da Região Metropolitana do Recife.

O AfroElo liga **histórias** a **pessoas reais**. Cada história publicada em *Raízes* termina em negócios, talentos e oportunidades da *Potência* que você pode conhecer, contratar ou apoiar. Esses vínculos são os **elos**.

---

## Demonstração

Acesse o MVP pelo link ou escaneie o QR code com a câmera do celular:

**https://dazzling-paletas-ebbaf3.netlify.app/**

<p align="center"><img src="qrcode.png" alt="QR code para acessar o MVP do AfroElo" width="240"></p>

---

## Sumário

- [Demonstração](#demonstração)
- [Sobre o projeto](#sobre-o-projeto)
- [Seções do site](#seções-do-site)
- [Como funciona o elo](#como-funciona-o-elo)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Dados de demonstração](#dados-de-demonstração)
- [Design](#design)
- [Acessibilidade](#acessibilidade)
- [Contribuindo](#contribuindo)

---

## Sobre o projeto

Muita gente produz cultura negra no Recife, e muita gente procura esse trabalho. Falta um lugar que ligue as duas pontas. O AfroElo faz essa ligação: quem lê uma história sobre, por exemplo, culinária ou música encontra na mesma página os negócios e talentos daquela área.

O site fala com quem faz e com quem procura, em tom caloroso e direto, sem jargão.

## Seções do site

| Seção | Rota | O que é |
|---|---|---|
| **Descobrir** | `#inicio` | Página inicial com histórias em destaque, negócios e oportunidades próximas do prazo. |
| **Raízes** | `#raizes` | Histórias que explicam o que a cultura negra do Recife faz hoje. Cada uma mostra os elos conectados. |
| **Potência** | `#potencia` | Catálogo de negócios e talentos, com busca e filtros por categoria e cidade. |
| **Oportunidades** | `#oportunidades` | Mural de editais, cursos, mentorias, eventos e feiras, com os prazos mais próximos primeiro. |
| **Cadastrar iniciativa** | `#cadastrar` | Formulário para publicar um trabalho ou oportunidade no mapa. |

O rodapé mostra três indicadores que se atualizam a cada cadastro e a cada contato:

- **Negócios conectados**: perfis ativos na Potência.
- **Elos gerados**: ligações automáticas entre histórias, perfis e oportunidades.
- **Circulação estimada**: valor estimado que a rede movimentou.

## Como funciona o elo

1. Uma iniciativa se cadastra e escolhe uma **categoria**.
2. O sistema liga o perfil, de forma automática, às histórias de Raízes da mesma categoria.
3. Quem lê a história vê os **elos conectados** e pode abrir o perfil ou entrar em contato (WhatsApp e Instagram).
4. Cada cadastro e cada contato atualizam os indicadores do rodapé.

Depois de cadastrar, a pessoa vê um aviso dizendo em quantas histórias o perfil já aparece, com um link para elas.

## Tecnologias

- **HTML, CSS e JavaScript puros**: sem framework, sem build e sem dependências.
- **Página única (SPA)** com roteamento por `location.hash`.
- **`localStorage`** para guardar os cadastros feitos no navegador.
- **Google Fonts**: Fraunces (títulos) e Plus Jakarta Sans (texto e botões).

## Como executar

Não há nada para instalar.

```bash
git clone https://github.com/rennaneloii/AfroElo.git
cd AfroElo
```

Depois, escolha uma das opções:

**Opção 1:** abra o arquivo `index.html` direto no navegador.

**Opção 2:** sirva a pasta com um servidor local:

```bash
# Python
python -m http.server 8000

# ou Node.js
npx serve .
```

e acesse <http://localhost:8000>.

> As fontes vêm do Google Fonts, então a tipografia completa precisa de internet. Sem conexão, o site usa fontes do sistema.

## Estrutura do repositório

```
AfroElo/
├── index.html   # o site inteiro: marcação, estilos e script
└── README.md    # este arquivo
```

Dentro do `index.html`:

| Trecho | Conteúdo |
|---|---|
| `<style>` | Tokens de design (cores, tipografia, raios, sombras) e estilos de todas as telas. |
| `<body>` | Cabeçalho, `<main>`, rodapé com métricas, barra de abas inferior (mobile) e diálogos de perfil e oportunidade. |
| `<script>` | Dados, armazenamento, rotas e renderização das telas. |

## Dados de demonstração

Todo o conteúdo é de demonstração. Os cadastros novos ficam **apenas no navegador** de quem os fez, no `localStorage`, e não são enviados a nenhum servidor.

Para voltar ao estado original, use o botão **Restaurar dados da demo** no rodapé do site.

## Design

- **Paleta (60/30/10):** areia `#FAF7F2` como base, branco e verde-floresta `#16302B` como apoio, e terracota `#C85A32` só nas ações. O ocre `#D99B26` faz o papel de fio entre as partes.
- **Tipografia:** Fraunces nos títulos e Plus Jakarta Sans no texto.
- **Layout:** grade editorial assimétrica. No celular há uma barra de abas na parte de baixo, e no desktop o menu fica no topo, centralizado.
- **Ideia visual:** no topo da página, um card de história ligado por um fio ocre a um card de negócio.

## Acessibilidade

- Marcos semânticos (`header`, `nav`, `main`, `footer`) e `aria-label` nas navegações.
- Diálogos nativos `<dialog>` com botão de fechar rotulado.
- Avisos em região `aria-live`.
- Respeito à preferência de movimento reduzido do sistema.
- Layout responsivo, do celular ao desktop.

## Contribuindo

Sugestões e correções são bem-vindas.

1. Faça um fork do repositório.
2. Crie uma branch: `git checkout -b minha-melhoria`.
3. Faça o commit: `git commit -m "Descreve a melhoria"`.
4. Envie a branch: `git push origin minha-melhoria`.
5. Abra um Pull Request.

---

<p align="center">Feito com carinho para a cultura negra da Região Metropolitana do Recife.</p>
