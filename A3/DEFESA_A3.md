# Guia de Defesa — Assignment 3: 3D Pickagram (`#100 WOLF`)

Este documento explica, de forma simples e direta, como foi construído o **Assignment 3**, o papel de cada ficheiro e os conceitos matemáticos/gráficos mais importantes para responderes com confiança na defesa.

---

## 1. Visão Geral do Projeto

No Assignment 2 tínhamos um Tangram **2D** (peças planas desenhadas à mão no código).  
No **Assignment 3**, demos o salto para **3D**:
- As peças passaram a ser modelos 3D com volume e facetas piramidais reais do **Pickagram** (modelados no Blender e importados de ficheiros `.obj`).
- Tudo está colocado em cima de uma **mesa** (`Table`).
- As peças animam suavemente entre duas posições em planos distintos:
  1. **Caixa fechada** (deitada no plano horizontal $X \times Z$, sobre a mesa).
  2. **Lobo (#100)** (em pé no plano vertical $X \times Y$, perpendicular à mesa).
- Temos **2 câmaras orbitais** independentes que rodam à volta de um alvo usando **quaterniões** (para nunca sofrerem de *Gimbal Lock*).

---

## 2. Organização dos Ficheiros (Quem faz o quê?)

| Ficheiro | Função Principal |
| :--- | :--- |
| `main.cpp` | Inicializa GLFW/GLEW, compila os shaders, carrega os `.obj`, monta o grafo de cena, gere eventos de rato/teclado e corre o *loop* principal de renderização. |
| `Shader.h/.cpp` | Compila o Vertex e Fragment Shader e envia variáveis (`uniforms` como matrizes e cores) para a GPU. |
| `Mesh.h/.cpp` | Guarda a geometria na GPU usando **VAO**, **VBO** e **EBO** (vértices com `Position` e `Normal`) e executa `glDrawElements` / `glDrawArrays`. |
| `ModelLoader.h/.cpp` | Lê os ficheiros `.obj` (usando Assimp quando disponível ou o leitor OBJ nativo) e devolve um objeto `Mesh`. |
| `SceneNode.h/.cpp` | Implementa o **Grafo de Cena** hierárquico (nó pai $\to$ nós filhos) para compor matrizes automaticamente. |
| `Table.h/.cpp` | Cria o nó da mesa e implementa o arrasto horizontal com o botão esquerdo do rato relativo à orientação da câmara. |
| `Animation.h/.cpp` | Guarda as duas configurações (`boxConfig` e `wolfConfig`) e faz a interpolação contínua (`LERP` + `SLERP`) com as setas do teclado. |
| `Camera.h/.cpp` | Implementa a câmara orbital sem *Gimbal Lock* (com quaterniões), zoom, e projeção Perspetiva / Ortográfica. |

---

## 3. Geometria 3D e Modelos do Blender

### Como foram feitas as peças?
As 7 peças foram modeladas no Blender (`A3/tangram/source/Tangram.fbx`) seguindo as proporções reais do **Pickagram** baseadas na sequência de Fibonacci:
- O quadrado fechado tem lado **$89\text{ mm}$** (normalizado no espaço canónico do nosso código para $2\sqrt{2} \approx 2{,}8284$).
- A espessura varia com facetas piramidais: **$13\text{ mm}$** nos bordos exteriores até **$55\text{ mm}$** no ápice central.
- Como cada peça ocupa uma zona diferente dessa pirâmide 3D, exportámos **7 ficheiros individuais** (`piece1.obj` a `piece7.obj`) além da mesa (`table.obj`).

### Porque normalizámos a origem de cada peça?
Ao exportar do Blender para `.obj`, cada peça foi centrada no seu **canto de referência** (ângulo reto nos triângulos, canto inferior esquerdo no quadrado e paralelogramo) com os catetos alinhados nos eixos $+X$ e $+Y$.  
**Vantagem:** Quando rodamos uma peça na animação, ela roda à volta do seu próprio eixo local em vez de "voar" em arcos gigantes à volta do centro da cena.

### Como entram no OpenGL?
1. `ModelLoader::loadModel(...)` lê as posições $(x, y, z)$, normais $(nx, ny, nz)$ e triângulos de cada `.obj`.
2. `Mesh` cria:
   - **VBO** (*Vertex Buffer Object*): envia a lista de `Vertex` (`Position` + `Normal`) para a memória da placa gráfica.
   - **EBO** (*Element Buffer Object*): envia os índices dos triângulos para evitar duplicar vértices.
   - **VAO** (*Vertex Array Object*): guarda a configuração de leitura (`location = 0` para posição, `location = 1` para normal).

---

## 4. Cores e Volumetria sem Iluminação Complexa (Shaders)

O enunciado pede que cada peça tenha uma cor distinta, mas com **tonalidades diferentes por face** para se perceber o volume 3D mesmo sem um sistema de luzes completo.

- **Vertex Shader** (`main.cpp`):
  - Transforma cada vértice para o espaço do mundo com `u_Model` e depois para o ecrã com `u_Projection * u_View`.
  - Transforma o vetor normal com a matriz normal `mat3(transpose(inverse(u_Model)))` para que as normais rodem corretamente quando a peça roda ou a mesa se move.
- **Fragment Shader** (`main.cpp`):
  - Pega na normal `N` da face e calcula um fator de brilho (`tint`):
    ```glsl
    float tint = 0.65 + 0.35 * (N.y * 0.45 + N.z * 0.35 + N.x * 0.20);
    tint = clamp(tint, 0.40, 1.08);
    FragColor = vec4(u_BaseColor.rgb * tint, u_BaseColor.a);
    ```
  - Faces que apontam em direções diferentes têm valores diferentes de `(N.x, N.y, N.z)`, logo recebem tonalidades ligeiramente mais claras ou mais escuras da mesma cor base (`u_BaseColor`). Isto torna todas as arestas e facetas do Pickagram imediatamente legíveis!

---

## 5. Grafo de Cena (`SceneNode`) e Movimento da Mesa (`Table`)

### Como funciona a hierarquia?
Em vez de calcular manualmente a posição final de cada objeto, organizámos a cena em árvore:
```
Root (sceneRoot)
 └── Table (tableInstance->node)
      ├── Piece1_LargeTri1
      ├── Piece2_LargeTri2
      ├── Piece3a_Parallelo
      ├── Piece4_SmallTri1
      ├── Piece5_Square
      ├── Piece6_SmallTri2
      └── Piece7_MediumTri
```
Em `SceneNode::update(parentWorldMatrix)`:
$$\text{worldTransform} = \text{parentWorldMatrix} \times \text{localTransform}$$
Cada nó calcula a sua matriz global multiplicando a matriz do pai pela sua própria matriz local, e passa esse resultado aos filhos.

### Porque é que mover a mesa arrasta o Pickagram?
Porque as 7 peças são **filhas** do nó `Table`. Quando arrastamos o rato com o **botão esquerdo**, alteramos apenas `Table::position` (ou seja, o `localTransform` da mesa). Na atualização do grafo, todas as peças herdam automaticamente essa translação — sem interferir com a animação local de cada peça!

### Como a mesa se move "relativa à câmara"?
Em `Table::moveWithMouse`:
- Pedimos à câmara ativa os seus vetores `getRight()` e `getForward()`.
- Projetamo-los no plano horizontal da mesa ($Y = 0$) zerando a componente $y$ e normalizando (`flatRight` e `flatForward`).
- Assim, arrastar para a esquerda/direita move sempre na lateral do ecrã, e arrastar para cima/baixo afasta/aproxima da câmara, independentemente de para onde a câmara esteja rodada.

---

## 6. Animação Entre Caixa e Lobo (`AnimationManager`)

O `AnimationManager` controla uma variável `progress` $\in [0.0, 1.0]$:
- `progress = 0.0` $\rightarrow$ **Caixa fechada** (`boxConfig`), deitada no plano horizontal $X \times Z$ com `yLevel = 0.873952f * boxScale` para que a base assente exatamente sobre o tampo da mesa em $Y = 0$.
- `progress = 1.0` $\rightarrow$ **Lobo** (`wolfConfig`), em pé no plano vertical $X \times Y$ com as patas em $Y \approx 0$.

### Como funciona a interpolação contínua?
Quando manténs premida a **Seta Esquerda** (`progress` diminui) ou **Seta Direita** (`progress` aumenta), o valor varia proporcionalmente ao `deltaTime` (independente dos FPS):
- **Posição e Escala — LERP** (*Linear Interpolation*): `glm::mix(box, wolf, progress)`
- **Rotação — SLERP** (*Spherical Linear Interpolation*): `glm::slerp(boxRot, wolfRot, progress)` usando quaterniões!
  - *Porquê SLERP e não LERP nas rotações?* Porque o SLERP interpola pelo caminho mais curto na esfera de rotações com velocidade angular constante, evitando deformações ou rotações estranhas.
- Se soltares a tecla a meio, o `progress` fica guardado exatamente onde parou, podendo retomar ou inverter a qualquer momento.

---

## 7. Câmaras Orbitais e Prevenção de *Gimbal Lock* (`Camera`)

### Funcionalidades implementadas
- **2 Câmaras independentes** (`cameras[0]` focada no Lobo em pé; `cameras[1]` elevada a $-50^\circ$ com vista aérea sobre a Caixa na mesa).
- **Tecla `C`**: alterna `activeCameraIndex` entre `0` e `1`. Como cada `Camera` guarda o seu próprio `target`, `distance`, `orientation` e `isPerspective`, o estado de cada câmara mantém-se intacto enquanto usas a outra.
- **Tecla `P`**: alterna entre projeção **Perspetiva** (`glm::perspective`) e **Ortográfica** (`glm::ortho`). Na ortográfica, `orthoHeight = distance * 0.45f` para que o tamanho aparente acompanhe o zoom!
- **Scroll do rato**: altera `distance` entre `2.0` e `50.0`.
- **Redimensionamento da janela**: `framebuffer_size_callback` atualiza `glViewport` e o `aspect` das duas câmaras para que a cena nunca fique esticada.

### O que é *Gimbal Lock* e como o evitámos?
- **O problema:** Se usássemos ângulos de Euler (`yaw`, `pitch`, `roll`), ao olhar diretamente de cima para baixo ($\text{pitch} = \pm 90^\circ$), dois eixos de rotação alinham-se e perde-se um grau de liberdade — a câmara "trava" ou dá um salto brusco. Além disso, `glm::lookAt(pos, target, vec3(0,1,0))` falha nos polos porque `forward` fica paralelo a `up` (`cross(f, up) = 0`).
- **A nossa solução com Quaterniões:**
  1. A orientação da câmara é guardada num único quaternião unitário `glm::quat orientation`.
  2. Ao arrastar com o botão direito (`Camera::orbit`), criamos quaterniões incrementais de `qPitch` (eixo $X$ local) e `qYaw` (eixo $Y$ local) e multiplicamos:
     `orientation = glm::normalize(orientation * qPitch * qYaw);`
  3. Construímos a **Matriz de Vista** diretamente sem usar `glm::lookAt`:
     $$\text{View} = T(0, 0, -\text{distance}) \cdot R(\text{conjugate}(\text{orientation})) \cdot T(-\text{target})$$
  Desta forma, não há singularidades em ponto nenhum da esfera — podes orbitar continuamente passando por cima ou por baixo da mesa sem qualquer salto!

---

## 8. Folha de Cola Rápida (Controlos e Perguntas Típicas na Defesa)

### Controlos da Aplicação
| Input | Ação |
| :--- | :--- |
| **Botão Direito + Arrastar** | Orbitar a câmara ativa (com quaterniões) |
| **Botão Esquerdo + Arrastar** | Mover a mesa (e o Pickagram) nas direções frontal/lateral da câmara |
| **Scroll do Rato** | Zoom in / Zoom out |
| **Seta Esquerda ($\leftarrow$)** *(manter)* | Animar para a Caixa (plano $X \times Z$) |
| **Seta Direita ($\rightarrow$)** *(manter)* | Animar para o Lobo (plano $X \times Y$) |
| **C** | Trocar entre Câmara 1 (Lobo) e Câmara 2 (Caixa) |
| **P** | Alternar Projeção Perspetiva / Ortográfica |
| **R** | Repor a mesa no centro `(0, 0, 0)` |
| **ESC / Q** | Fechar aplicação |

### Perguntas Frequentes que o Professor pode fazer
1. **Como garantes que não há Gimbal Lock na câmara?**
   > "Não uso ângulos de Euler acumulados nem `glm::lookAt`. Guardo a orientação num `glm::quat`, aplico rotações incrementais multiplicando quaterniões normalizados, e construo a matriz de vista diretamente com `T(-distance) * R(conjugate(orientation)) * T(-target)`."
2. **Porque é que as peças acompanham a mesa quando a arrastas?**
   > "Porque no grafo de cena (`SceneNode`), as 7 peças são filhas do nó da `Table`. Ao atualizar o grafo, `worldTransform = parentWorldMatrix * localTransform`, pelo que qualquer translação na mesa propaga-se automaticamente às peças."
3. **Como é que se distingue o volume 3D se não há luzes pontuais ou Phong?**
   > "No Fragment Shader multiplicamos a cor base da peça por um fator `tint` calculado a partir do vetor normal da face (`N.x`, `N.y`, `N.z`). Faces com orientações diferentes ficam com tonalidades distintas."
4. **Como funciona o zoom na projeção ortográfica?**
   > "Na projeção ortográfica não há divisão por profundidade, por isso ajustamos a altura da caixa ortográfica (`orthoHeight = distance * 0.45f`) proporcionalmente à distância da câmara ao alvo."
5. **Como funciona a animação entre a Caixa e o Lobo?**
   > "Temos dois conjuntos de transformações (`boxConfig` e `wolfConfig`) e um parâmetro `progress` entre 0 e 1 controlado pelas setas com base no `deltaTime`. A posição e escala são interpoladas linearmente (`glm::mix`) e a rotação é interpolada esfericamente com quaterniões (`glm::slerp`)."
