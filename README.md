# Portfólio Luciene Venâncio

Este repositório reúne uma versão enxuta, organizada e pronta para publicação no GitHub do portfólio institucional de Luciene Venâncio, arquiteta e urbanista.

O projeto foi estruturado como um site estático, com foco em boa apresentação visual, navegação fluida e manutenção simples. A proposta aqui não foi apenas "subir uma página", mas transformar o material em uma vitrine digital mais limpa, profissional e fácil de entender para quem visita o repositório.

## Sobre o projeto

O site apresenta:

- apresentação profissional da arquiteta
- áreas de atuação
- trajetória e experiência técnica
- seleção de projetos e estudos urbanos
- seção de propósito profissional
- canais de contato e formulário de mensagem

Além do conteúdo institucional, o front-end foi organizado para transmitir uma sensação mais editorial e contemporânea, com atenção a tipografia, hierarquia visual, responsividade e pequenos movimentos de interface.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript vanilla
- Formspree para envio do formulário de contato
- Google Fonts para tipografia

## Principais características

- site estático, sem dependência de framework
- estrutura leve e fácil de publicar no GitHub Pages
- layout responsivo para desktop e mobile
- animações suaves com `IntersectionObserver` e `requestAnimationFrame`
- efeito de parallax em elementos visuais principais
- organização simplificada de assets e imagens do portfólio
- código limpo para manutenção futura

## Estrutura do projeto

```text
.
|-- index.html
|-- README.md
|-- css/
|   `-- style.css
|-- js/
|   `-- main.js
`-- assets/
    |-- favicon.png
    |-- optimized/
    |-- profile/
    `-- projetos/
        `-- galeria/
```

## Como executar localmente

Como este é um projeto estático, você pode abrir o arquivo `index.html` diretamente no navegador.

Se preferir uma experiência melhor durante ajustes locais, use uma extensão como Live Server no VS Code ou qualquer servidor simples. Exemplo com Python:

```bash
python -m http.server 8000
```

Depois, acesse:

```text
http://localhost:8000
```

## Publicação

Este projeto está pronto para ser publicado no GitHub Pages.

Passo a passo:

1. envie os arquivos para o repositório remoto
2. ative o GitHub Pages nas configurações do repositório
3. escolha a branch principal e a pasta raiz
4. aguarde a geração da URL pública

## Pontos de destaque técnicos

- O cabeçalho ajusta automaticamente o espaçamento da página para evitar sobreposição com a navegação fixa.
- As animações de entrada respeitam acessibilidade com suporte a `prefers-reduced-motion`.
- As imagens da seção de projetos foram reorganizadas com nomes legíveis para deixar o repositório mais profissional.
- O CSS foi reduzido para manter apenas estilos realmente usados pela versão atual do site.

## Contexto deste repositório

Esta versão foi preparada para apresentação no GitHub de forma mais organizada e objetiva. O foco foi remover arquivos de processo, limpar a estrutura e deixar apenas o que realmente faz parte da experiência final do site.

Em outras palavras: quem abrir este repositório encontra um projeto mais direto, mais bonito de navegar e mais fácil de manter.

## Conteúdo e créditos

As informações profissionais, imagens e contatos exibidos no site dizem respeito ao portfólio de Luciene Venâncio.

Este repositório registra a implementação front-end e a organização da versão publicada no GitHub.

## Melhorias futuras

- adicionar preview visual do projeto no README
- configurar domínio personalizado, se necessário
- incluir política de uso de conteúdo e licença do código
- adicionar otimização extra de imagens, se quiser reduzir ainda mais o peso total

