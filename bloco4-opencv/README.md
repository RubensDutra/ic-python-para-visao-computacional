# Bloco 4 — OpenCV

**Projeto:** IC-FAPEMA — Detecção de capacetes em motociclistas via drone

## O que é este bloco

OpenCV é a principal biblioteca de visão computacional. Aqui você aprende a carregar, manipular e desenhar sobre os frames do drone — o pré-processamento e o pós-processamento que acompanham o YOLO.

| Biblioteca | Para que serve no projeto |
|---|---|
| **OpenCV (`cv2`)** | Ler e salvar imagens, corrigir cores (BGR/RGB), redimensionar, recortar, converter para cinza e desenhar bounding boxes com rótulos |

## Aulas

| Aula | Tópico | Funções principais | Status |
|---|---|---|---|
| 4.1 | Carregar e exibir imagens | `imread`, `cvtColor` (BGR→RGB), `resize`, `imwrite` | ✅ Concluída |
| 4.2 | Manipular imagens: recorte, escala de cinza e canais de cor | slicing (ROI), `COLOR_BGR2GRAY`, `split`, `merge` | ✅ Concluída |
| 4.3 | Desenhar bounding boxes com OpenCV | `rectangle`, `putText`, `copy` | ✅ Concluída |
| Projeto integrador | Pipeline completo de processamento de um frame do drone | todas as anteriores | ✅ Concluído |

## Estrutura

```
bloco4-opencv/
├── aulas/
├── exercicios/
├── projeto-integrador/
└── README.md
```
