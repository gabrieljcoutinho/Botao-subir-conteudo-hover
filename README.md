# Advanced Animated Button — Skew & Slide Effect

Este projeto apresenta um botão de alta performance desenvolvido exclusivamente com **HTML5** e **CSS3**. O diferencial está na transição geométrica complexa que utiliza inclinação e troca de camadas para criar uma experiência de usuário (UX) moderna e fluida.

---

## 🚀 Destaques Técnicos

### 1. Geometria e Transformações
O efeito de preenchimento é gerado por um pseudo-elemento (`:after`) configurado com uma inclinação de **9.3 graus** (`skewY`). No estado inicial, sua escala vertical é zero (`scaleY(0)`), e ao passar o mouse, ele se expande para cobrir todo o botão, criando uma transição diagonal orgânica.

### 2. Animação com Curva de Bézier
Para evitar movimentos mecânicos e lineares, o botão utiliza a função de temporização `cubic-bezier(0.48, 0, 0.12, 1)`. Isso confere à animação uma aceleração e desaceleração suave, elevando o nível de polimento da interface.

### 3. Gerenciamento de Camadas (Z-Index)
O componente é estruturado em três níveis de profundidade:
* **Camada Inferior:** Fundo branco original e bordas.
* **Camada Intermediária:** O fundo preto animado que sobe no hover.
* **Camada Superior:** Os elementos `<span>` que contêm os textos, garantindo que a tipografia sempre esteja visível sobre as cores de fundo.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5**: Estrutura semântica e acessibilidade com `role="button"`.
* **CSS3**: Manipulação de pseudo-elementos, transformações 2D, transições e sistema de camadas.

---

## 📂 Estrutura do Código

Para o funcionamento correto, o botão exige a seguinte hierarquia de elementos:

```html
<button class="button1" role="button">
  <span class="text">Texto Inicial</span>
  <span>Texto de Hover</span>
</button>

<img width="334" height="68" alt="Image" src="https://github.com/user-attachments/assets/716066e6-50e2-4812-a7eb-f63c1c1bbe9d" />

<img width="494" height="151" alt="Image" src="https://github.com/user-attachments/assets/bc8b1500-f952-4f7b-ba12-6bc2e51119ea" />

<img width="138" height="88" alt="Image" src="https://github.com/user-attachments/assets/cb149db2-bf9d-41b3-a204-af0a83badc4e" />
