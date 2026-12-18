# VR №2. Сигнальная лампа

На стартовом пульте справа находится круглая кнопка **GRIP**, слева — лампа **SIGNAL**. Наведите контроллер на кнопку и нажмите боковую клавишу Grip. Кнопка утопится, лампа загорится и осветит стол. Отпустите Grip — свет останется включённым. Нажмите ещё раз, чтобы его погасить.

[Скачать приложение для Windows x64](https://github.com/Quadrog101/VrLab2/releases/latest/download/VrLab2-Windows.zip) · [Инструкция по запуску](RUN.md)

| До нажатия | После нажатия |
| --- | --- |
| ![Лампа выключена](Documentation/SignalOff.png) | ![Лампа освещает пульт](Documentation/SignalOn.png) |

## Как устроено

В [основной сцене](Assets/XRI_Examples/Scenes/XRI_Examples_Main.unity) найдите **Lab 2 - Signal Station → Signal Button**. Компонент [XRGripButton](Assets/XRI_Examples/UI_3D/Scripts/XRGripButton.cs#L98) работает в режиме **Toggle Button**. При каждом выборе кнопки метод `StartTogglePress` меняет состояние переключателя и положение кнопки.

В инспекторе у кнопки настроены два события. **On Press** назначает линзе светящийся материал `Lights` и включает точечный источник `Amber light`. **On Release** при следующем нажатии возвращает материал `Peg_Orange` и выключает источник света.

Проект основан на [XR Interaction Toolkit Examples от Unity](https://github.com/Unity-Technologies/XR-Interaction-Toolkit-Examples/tree/881f7e197c7b0958621ebd1a05f249bbe254d36f). В сцену добавлен пульт с лампой и подсказкой. В исходном компоненте кнопки исправлено отключение в режиме переключателя. [Лицензия примера](LICENSE.md).
