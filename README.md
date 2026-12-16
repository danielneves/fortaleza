# Fortaleza antes da cidade

Uma experiência interativa para explorar, comparar e imaginar as transformações da paisagem da região de Fortaleza. O projeto combina uma cena jogável com uma sequência narrativa de descobertas: da cidade contemporânea a uma reconstrução interpretativa de aproximadamente 10 mil anos atrás.

**Acesse:** https://danielneves.github.io/fortaleza/

## O que você encontra

- Dois períodos para alternar: **Fortaleza hoje** e **há cerca de 10 mil anos**.
- Uma sequência guiada de capítulos, além de marcadores que podem ser explorados livremente.
- Um personagem em terceira pessoa para percorrer a paisagem.
- Elementos ambientais e urbanos simplificados, com ilustrações e textos contextualizando as descobertas.
- Interface adaptada para desktop e celular, com tratamento visual inspirado em papel e pintura aquarelada.

## Controles

| Ação | Como fazer |
|---|---|
| Caminhar | Teclas **W, A, S, D** |
| Olhar ao redor | Arrastar o mouse ou o dedo na cena |
| Aproximar/afastar | Scroll do mouse |
| Visão aérea | Botão **Visão aérea** |
| Explorar um tema | Selecionar um marcador |
| Seguir a narrativa | **Começar a história**, depois Anterior/Próximo |
| Trocar de época | Botões **Fortaleza hoje** e **Há 10 mil anos** |
| No celular | Usar o direcional na tela |

Ao entrar na área do mar no cenário atual, o personagem mantém o corpo visível, retira a camisa e passa a usar sunga.

## Tecnologias

- HTML, CSS e JavaScript.
- [Three.js](https://threejs.org/) para a cena interativa, com materiais chapados e uma camada visual texturizada para sugerir papel e pigmento aquarelado.
- Three.js carregado por CDN; é necessária conexão com a internet.

## Executar localmente

Como o projeto usa módulos JavaScript, abra a pasta por meio de um servidor HTTP local (em vez de abrir o HTML diretamente como arquivo).

Por exemplo, com Python instalado:

```bash
python -m http.server 8000
```

Depois, acesse http://localhost:8000.

## Publicação

O site é publicado pelo **GitHub Pages**, a partir da branch `main` e da pasta `/(root)`.

Configuração: **Settings → Pages → Deploy from a branch → main → /(root)**.

Endereço público: https://danielneves.github.io/fortaleza/

## Nota histórica e limites da reconstrução

A cena de aproximadamente 10 mil anos é uma **reconstrução interpretativa e educativa**. Não é um modelo geográfico, paleoclimático ou arqueológico em escala, nem uma afirmação de que os elementos representados existiram exatamente nos locais mostrados.

A linha de costa, os rios, a vegetação, o acampamento e a fauna são recursos visuais esquemáticos. Os animais, em particular, são ilustrativos: sua presença na cena não comprova ocorrência local em uma data específica. O projeto deve ser entendido como uma experiência de exploração e divulgação, não como substituto de pesquisa arqueológica, paleontológica ou ambiental.

## Próximos passos

A direção narrativa e o grau de realismo histórico poderão ser aprofundados em uma próxima etapa, preservando a distinção entre evidências documentadas, hipóteses científicas e escolhas cenográficas.
