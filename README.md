<escape><h1 align="center">🏐 Footvolleyball Object Tracking</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-success?style=for-the-badge" alt="Status Badge">
</p>

<p align="center">
  <i>Experimento de rastreamento de uma bola de futevôlei e identificação de possíveis pontos utilizando OpenCV.</i><br>
  <b>Autor:</b> Caetano Bordin
</p>

---

## 🧩 Sobre o Projeto

O **Footvolleyball Object Tracking** é um projeto desenvolvido em Python com a biblioteca OpenCV, utilizando o algoritmo **CSRT (Discriminative Correlation Filter with Channel and Spatial Reliability)** para rastrear objetos em vídeos.

O programa permite selecionar manualmente uma região do vídeo, delimitando o objeto que será acompanhado. A partir dessa seleção, o algoritmo tenta identificar e acompanhar sua posição nos frames seguintes, atualizando continuamente um retângulo ao redor dele.

Neste projeto, o objeto escolhido foi uma bola de futevôlei. Entretanto, devido à alta velocidade de seu movimento, o algoritmo apresentou dificuldades para manter o rastreamento durante o vídeo.

Além disso, o programa calcula a distância entre o centro da região rastreada e um ponto de referência. Quando essa distância é de até 20 pixels, uma mensagem indicando um possível ponto é exibida.

O projeto também registra visualmente a trajetória do objeto por meio das coordenadas de seu centro.

## 🧰 Tecnologias Utilizadas

- **Python** — linguagem utilizada no desenvolvimento.
- **OpenCV (cv2)** — processamento de vídeo, rastreamento de objetos e desenho de elementos.
- **Math** — cálculos matemáticos, incluindo o cálculo de distância euclidiana.

### Algoritmo CSRT

O CSRT é um algoritmo de rastreamento visual que utiliza filtros de correlação para acompanhar um objeto selecionado ao longo de um vídeo.

Ele considera informações espaciais e características dos canais de imagem para melhorar a localização do objeto durante o rastreamento.

Apesar dessas características, objetos com movimentos muito rápidos podem representar um desafio para o algoritmo, como observado neste experimento.

## ⚙️ Funcionalidades

- 🎞️ Carregamento do vídeo `footvolleyball.mp4`;
- 🎯 Seleção manual da bola que será rastreada;
- 📦 Criação de uma região delimitadora (*Bounding Box*);
- 🔍 Rastreamento utilizando o algoritmo CSRT;
- 🟩 Atualização da posição do retângulo a cada frame;
- 📍 Identificação do centro do objeto rastreado;
- 🥅 Definição de um ponto de referência;
- 📏 Cálculo da distância entre o objeto e o ponto de referência;
- 🏐 Exibição da mensagem "Ponto!" quando a distância é de até 20 pixels;
- 🔴 Registro visual da trajetória percorrida pelo objeto;
- ❌ Exibição de "Errou" quando o rastreador não consegue localizar o objeto;
- ⏹️ Interrupção do programa pela barra de espaço.

## 🔄 Como Funciona

O funcionamento do programa pode ser dividido em seis etapas:

**1. Carregamento do vídeo**

O OpenCV abre o arquivo `footvolleyball.mp4` e lê seu primeiro frame.

**2. Seleção do objeto**

O usuário seleciona manualmente, com o mouse, a região que deseja acompanhar — neste caso, a bola de futevôlei.

**3. Inicialização do rastreador**

O algoritmo CSRT recebe a imagem inicial e a região selecionada para iniciar o acompanhamento.

**4. Rastreamento contínuo**

A cada novo frame, o método `tracker.update()` tenta localizar o objeto e atualizar suas coordenadas.

Como a bola apresenta movimentos muito rápidos, o rastreador encontra dificuldades para acompanhá-la continuamente, o que limita os resultados obtidos.

**5. Cálculo da distância e identificação do ponto**

O programa calcula o centro da Bounding Box e utiliza a fórmula da distância euclidiana para medir sua distância até o ponto de referência definido:

```python
dist = math.sqrt(((c1 - p1)**2) + ((c2 - p2)**2))
```

Quando a distância é menor ou igual a 20 pixels, a mensagem **"Ponto!"** é exibida na tela.

**6. Registro da trajetória**

As coordenadas do centro do objeto são armazenadas em duas listas (`xs` e `ys`). Esses pontos são utilizados para representar visualmente a trajetória percorrida pelo objeto ao longo do vídeo.

## 📚 Aprendizados

Durante o desenvolvimento, foram trabalhados conceitos importantes de visão computacional:

- Captura e processamento de vídeos;
- Rastreamento de objetos (*Object Tracking*);
- Utilização de algoritmos de rastreamento;
- Seleção de regiões de interesse (*ROI*);
- Coordenadas e dimensões de *Bounding Boxes*;
- Identificação do centro de objetos;
- Cálculo de distância euclidiana;
- Armazenamento de coordenadas em listas;
- Representação visual de trajetórias;
- Identificação de eventos a partir de posições espaciais;
- Limitações de algoritmos de rastreamento diante de objetos em alta velocidade.

## 🕹️ Como Executar

1. Instale a versão do OpenCV que disponibiliza os algoritmos de tracking:

```bash
pip install opencv-contrib-python
```

2. Coloque o arquivo `footvolleyball.mp4` na mesma pasta do programa.

3. Execute o arquivo Python:

```bash
python main.py
```

4. Quando o primeiro frame aparecer, selecione com o mouse a região da bola e confirme a seleção.

5. Observe o rastreamento, a trajetória e a identificação de possíveis pontos.

6. Para encerrar o programa, pressione a **barra de espaço**.

## 📜 Licença

O código pode ser usado somente para **fins educacionais**.

É permitida a modificação e redistribuição, desde que os autores sejam citados e a licença original seja mantida.

O software é fornecido **"como está"**, sem garantias de qualquer tipo, explícitas ou implícitas. Os autores não são responsáveis por quaisquer danos decorrentes do uso do software.

## 👨‍💻 Autor

**Caetano Bordin**

🔗 [@Caetano-2012](https://www.github.com/Caetano-2012)

---
