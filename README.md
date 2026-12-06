# RideX

Página estática de vitrine de motos com um carrossel de dois modelos (Big Trail e Sport Chief), feita com HTML, CSS e JavaScript puros.

## Funcionalidades

- Cabeçalho com logo e menu (Home, Carros, Fale Conosco)
- Carrossel com botões de anterior e próximo; cada slide mostra imagem, categoria, nome do modelo, descrição e botão "Saiba Mais"
- Indicador numérico do slide ativo

Os links do menu, os botões "Saiba Mais" e os textos de descrição são provisórios (os links apontam para `#` e a descrição é texto de preenchimento).

## Estrutura

```text
.
├── index.html
├── css/style.css
├── js/script.js    # Lógica do carrossel
└── img/            # Logo e imagens das motos
```

## Como executar

Não há dependências nem etapa de build. Abra o `index.html` no navegador ou sirva a pasta com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

- HTML5, CSS3 e JavaScript
- Fontes League Gothic e Poppins (Google Fonts, carregadas via internet)
