# Placa-mãe 

As placas-mãe são o componente central que conecta todos os outros hardwares de um computador. Embora não mudem o desempenho diretamente, elas são cruciais para a estabilidade e capacidade de energia do sistema.

## Importância da Placa-Mãe 

A placa-mãe, por si só, não aumenta o desempenho diretamente. No entanto, sua qualidade e capacidade de fornecer energia são fundamentais:

* Se a placa-mãe não conseguir fornecer energia suficiente, o PC pode começar a funcionar mais lentamente (`throttling`) para evitar superaquecimento ou danos.
* **VRM (Voltage Regulator Module):** O VRM é responsável por fornecer a energia correta para o processador e a memória. Um VRM ineficiente pode esquentar demais (`throttling`) e comprometer a estabilidade do sistema.
    * Quando o VRM não consegue alimentar o processador, ele esquenta e o sistema desliga.
    * Esse fenômeno é chamado de `throttling`.
    * Se o VRM atingir `120 °C` a `140 °C`, ativa-se uma trava de segurança.
    * `PWM` é mais eficiente e esquenta menos.
    * `MOSFETs` são os componentes usados no VRM para regular a energia.

---

## Modelos e Chipsets (Linhas AMD e Intel) 

Os chipsets das placas-mãe determinam as funcionalidades, o suporte a processadores e a capacidade de expansão.

### 🔹 AMD (Socket AM5 - Ryzen 7000-8000-9000)

* **A-Series (Ex: `A 626`):** Linha de entrada (`modelos básicos`, custo mais acessível).
* **B-Series (Ex: `B650` e `B 850`):** Linha intermediária (`bom custo-benefício`, mais recursos).
* **X-Series (Ex: `X 670` e `X 820`):** Topo de linha (`alto desempenho`, recursos avançados).

### 🔹 Intel

* **H-Series:** Linha de entrada (`voltada para uso básico`).
* **B-Series:** Linha intermediária (`equilíbrio entre preço e desempenho`).
* **Z-Series:** Topo de linha (`suporte a overclock e maiores recursos`).

---

## Conectores e Componentes Importantes 

### Conectores e Componentes Gerais

* **PWM:** Conectores da FAN para controle de rotação.
* **RGB 12V (4 pinos):** Iluminação simples.
* **ARGB 5V (3 pinos):** Iluminação endereçável (mais efeitos).

### Speaker e Beeps 

Quando existe um speaker na placa-mãe, ele emite sons de diagnóstico (`beeps`):

* **Bipes longos e espaçados:** Problema na memória `RAM`.
* **Bipes rápidos sem espaços:** Problema na placa de vídeo.

### POST (Power-On Self Test) 

* É o auto-teste de inicialização realizado pela placa-mãe.
* Identifica se os principais componentes estão funcionando corretamente.

### Conectores Importantes 

* **USB:**
    * `Portas azuis (3.0)`: mais rápidas.
    * `Portas pretas (2.0)`: mais lentas.
* **SATA:** Usadas para conectar `SSDs` e `HDDs`.
* **PCIe 1X:** Usado para placas adicionais como `Wi-Fi`, `capturas de vídeo`, etc.

---


### Modelos de Placas-mãe por Categoria

| Fabricante | Entrada | Intermediária | Topo de linha |
| :--- | :--- | :--- | :--- |
| **AMD** | A | B | X |
| **Intel** | H | B | Z |

---

