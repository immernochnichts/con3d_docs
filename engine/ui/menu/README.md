# Меню

![Сетка меню](../../../assets/menu-grid.png)

Структура `menu` хранит кнопки и их расположение на экране. При создании экран делится на равные **сегменты**; вы указываете, в каких сегментах какие кнопки находятся и сколько сегментов кнопка занимает.

## Поля структуры

| Поле | Назначение |
|------|-----------|
| `unitWidth`, `unitHeight` | число сегментов по горизонтали и вертикали |
| `buttonPointerMatrix` | матрица указателей на кнопки (`nullptr`, если сегмент пуст) |
| `buttonMergeMatrix` | матрица номеров: какую кнопку занимает сегмент |
| `selectedButton` | выбранная в данный момент кнопка |
| `mergeId_buttonPtr` | словарь «номер → кнопка» |

<u>Сегменты одной кнопки обязаны образовывать прямоугольник</u> — это проверяется при создании меню.

## Создание меню

Меню из тетриса — три кнопки по центру сетки 5 × 5:

```cpp
const u_char** buttonPlacementMatrix = new const u_char * [5];
buttonPlacementMatrix[0] = new u_char[5]{ NONE, NONE, NONE, NONE, NONE };
buttonPlacementMatrix[1] = new u_char[5]{ NONE, PUSH, PUSH, PUSH, NONE };
buttonPlacementMatrix[2] = new u_char[5]{ NONE, PUSH, PUSH, PUSH, NONE };
buttonPlacementMatrix[3] = new u_char[5]{ NONE, PUSH, PUSH, PUSH, NONE };
buttonPlacementMatrix[4] = new u_char[5]{ NONE, NONE, NONE, NONE, NONE };

const u_char** buttonMergeMatrix = new const u_char * [5];
buttonMergeMatrix[0] = new u_char[5]{ 0, 0, 0, 0, 0 };
buttonMergeMatrix[1] = new u_char[5]{ 0, 1, 1, 1, 0 };
buttonMergeMatrix[2] = new u_char[5]{ 0, 2, 2, 2, 0 };
buttonMergeMatrix[3] = new u_char[5]{ 0, 3, 3, 3, 0 };
buttonMergeMatrix[4] = new u_char[5]{ 0, 0, 0, 0, 0 };

menu* mainMenu = new menu(eg.screen, buttonPlacementMatrix, buttonMergeMatrix, 5, 5);
```

Первая матрица задаёт **типы** кнопок, вторая — **номера** сегментов (одинаковые числа объединяются в одну кнопку).

## Тексты и обработчики

У базовой структуры `button` нет поля `text`, поэтому её приводят к `buttonPush`:

```cpp
mainMenu->selectedButton = mainMenu->buttonPointerMatrix[0][1];
static_cast<buttonPush*>(mainMenu->buttonPointerMatrix[1][1])->text = L"PLAY";
static_cast<buttonPush*>(mainMenu->buttonPointerMatrix[2][1])->text = L"RESTART";
static_cast<buttonPush*>(mainMenu->buttonPointerMatrix[3][1])->text = L"EXIT";

mainMenu->buttonPointerMatrix[1][1]->onclick = mainMenuPlayBtn_Onclick;
mainMenu->buttonPointerMatrix[2][1]->onclick = mainMenuRestartBtn_Onclick;
mainMenu->buttonPointerMatrix[3][1]->onclick = mainMenuExitBtn_Onlick;
```

Затем создаётся контекст меню. Обработчик `INPUT_HANDLER_MENU` входит в состав движка:

```cpp
menuContext* mc = new menuContext(eg.screen, eg.userInputState,
                                  INPUT_HANDLER_MENU, *mainMenu, *cg);
```

## Отрисовка

`menuContext::render` вызывает `menu::construct`, а тот — метод `draw` у каждой кнопки. Базовая `button::draw` рисует рамку символами `#`; выбранная кнопка окрашивается в зелёный, остальные — в белый. Наследник `buttonPush` дополнительно выводит текст 8×8 шрифтом `font8x8_basic` по центру сегмента.

Флаг `isAccessible` определяет, можно ли выбрать кнопку клавишами WASD. Как меню вписывается в общую схему, описано в [архитектуре](../../architecture/).
