# Meu primeiro ambiente VR · Sala de estar na Unity

Montei uma sala de estar em 3D para estudar como a escala dos móveis, a iluminação e a posição da câmera influenciam a percepção do espaço em realidade virtual. O projeto faz parte da capacitação em Web3 e usa Unity e Meta XR.

[![Sala no editor da Unity com dois sofás, tapete, plantas e uma mesa lateral com livros](Print.png)](Print.png)

[Ver a cena](Assets/Scenes/Sala.unity) · [Modelos 3D](Assets/Modelos/) · [Texturas](Assets/Texturas/) · [Configuração XR](Assets/XR/)

## O que explorar na cena

A sala combina quatro paredes, dois sofás, um tapete, plantas e livros. Na captura acima, os ícones de câmera e áudio e a grade pertencem à visualização do editor.

| Para estudar | Procure na janela Hierarchy |
| --- | --- |
| Distribuição dos móveis e escala do ambiente | `Parede`, `Couch Free`, `Couch Free (1)` e `carpet` |
| Iluminação e sombras | `Directional Light` |
| Ponto de vista do usuário | `[BuildingBlock] Camera Rig` |
| Rastreamento das mãos e dos controles | Blocos `Hand Tracking` e `Controller Tracking` dos lados esquerdo e direito |

Uma forma de avaliar a composição é comparar a vista superior da sala com a perspectiva da câmera. Observe a altura dos sofás, o espaço livre diante do tapete e a distância entre os móveis e as paredes.

## Como abrir o projeto

1. Clone o repositório ou extraia o ZIP completo. Mantenha as pastas `Assets`, `Packages` e `ProjectSettings` na mesma pasta raiz.
2. No Unity Hub, adicione essa pasta e abra o projeto com o Unity Editor **6000.3.13f1**.
3. Aguarde a importação dos recursos e a resolução dos pacotes. Confira as mensagens do **Console**.
4. Na janela **Project**, abra [Assets/Scenes/Sala.unity](Assets/Scenes/Sala.unity). Essa é a cena habilitada na [configuração de build](ProjectSettings/EditorBuildSettings.asset). A pasta `Assets/_Recovery` contém cópias de recuperação.
5. Para inspecionar o cenário sem headset, use a aba **Scene**. Para conferir o rastreamento no modo **Play**, configure um dispositivo ou simulador XR compatível e verifique se a câmera e os controles acompanham os movimentos.

## Ambiente de desenvolvimento

| Componente | Versão registrada |
| --- | --- |
| Unity Editor | 6000.3.13f1 |
| Meta XR All-in-One SDK | 201.0.0 |
| Universal Render Pipeline | 17.3.0 |
| Input System | 1.19.0 |
| Unity OpenXR | 1.16.1 |
| Unity Meta OpenXR | 2.5.0 |

[Versão do editor](ProjectSettings/ProjectVersion.txt) · [Pacotes declarados](Packages/manifest.json) · [Dependências resolvidas](Packages/packages-lock.json)

## Projeto relacionado

Nesta sala, o foco é compor um ambiente interno e configurar o rastreamento em VR. Na [Ilha Medieval](https://github.com/tiagocopelli/Projeto-Metaverso), explorei um cenário externo e configurei dois objetos manipuláveis com o componente `Grabbable` do Meta XR Interaction SDK.

## Autor

[Tiago Lauriano Copelli](https://github.com/tiagocopelli)
