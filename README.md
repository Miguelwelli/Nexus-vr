# Nexus VR — MR Hand Tracking (Google Cardboard 2015)

Jogo de **Realidade Mista (MR)** para celular com **Google Cardboard 2015**: você vê o ambiente real pela **câmera traseira (passthrough)** e coleta orbes de energia virtuais usando a **mão** (hand tracking), com visão estereoscópica e distorção de lente do Cardboard.

## 🎮 Jogar agora

**https://miguelwelli.github.io/Nexus-vr/**

> Abra no navegador do celular (Chrome/Android ou Safari/iOS), permita **câmera + giroscópio**, coloque o celular no Cardboard e toque em **MODO CARDBOARD**.

## 🕹️ Como jogar

1. Coloque o celular no **Google Cardboard 2015** (lente estereoscópica).
2. Aponte a **câmera traseira** para o ambiente — o passthrough mostra o mundo real com orbes virtuais flutuando.
3. Mostre a **mão** para a câmera (hand tracking on-device via MediaPipe Hands).
4. **Belisque** (polegar + indicador) para coletar os orbes. Mova a mão para controlar o cursor.
5. Gire a cabeça (**giroscópio**) para olhar ao redor. Colete o máximo em **60 segundos** — combos e níveis aumentam os pontos!

**Sem mão?** Toque na tela para coletar o orbe no centro (fallback). **Sem câmera?** Escolha "VR puro" (ambiente virtual com estrelas).

## 🔒 Permissões (apenas câmera + giroscópio)

| Permissão | Uso |
|---|---|
| 📷 Câmera traseira | Passthrough MR + hand tracking (processado localmente) |
| 🧭 Giroscópio | Visão 360° no Cardboard |

**Nenhuma outra permissão** é solicitada (sem localização, microfone, contatos ou notificações). O vídeo nunca sai do aparelho.

## ⚙️ Tecnologia

- **Three.js** — renderização 3D estereoscópica (2 olhos, IPD 64mm, FOV 90°)
- **Shader de distorção Cardboard 2015** — barrel distortion (K1=0.22, K2=0.24, K3=0, scaleIn=0.1469, scale=0.9) + aberração cromática + vinheta
- **MediaPipe Hands** — hand tracking 100% on-device (21 landmarks, detecção de pinça)
- **DeviceOrientation API** — giroscópio com fallback de arrastar (desktop)
- **WebAudio** — sons sintetizados (sem arquivos externos)

## 📁 Estrutura

- `index.html` — jogo completo (HTML + CSS + JS em arquivo único)
- `.nojekyll` — habilita GitHub Pages

## 🚀 Publicação (GitHub Pages)

O jogo é publicado automaticamente via branch `gh-pages`:
**https://miguelwelli.github.io/Nexus-vr/**
