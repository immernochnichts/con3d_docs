# Архитектура

![Граф контекстов](../../assets/context-graph.png)

## Понятие контекста

Представьте экран как массив пикселей. **Контекст** описывает две вещи:

- как заполнить пиксели значениями на основе своих переменных — метод `render`;
- как его переменные реагируют на ввод — функция `handler` типа `inputHandler`.

Базовая структура `renderContext` хранит ссылки на экран и на текущий ввод пользователя, общие для всех контекстов:

```cpp
struct renderContext
{
	debugMode mode = Normal;
	screen& sc;
	const userin& userInputState;
	inputHandler handler;
	float frameDuration;
	virtual void render();

	virtual ~renderContext() {}
protected:
	renderContext(screen&, const userin&, const inputHandler);
};
```

Поле `frameDuration` — время с прошлого кадра. С его помощью значения меняются с заданной скоростью независимо от FPS.

## Готовые контексты

| Структура | Что содержит | Для чего |
|-----------|--------------|----------|
| `gameContext` | камеру `cam` и сцену `scene` | свободная 3D-локация |
| `menuContext` | меню `menu` и ссылку на граф | экран меню |
| `tetrisContext` | камеру, сцену и состояние игры | [тетрис](../../tetris/context/) |

## Граф контекстов

Контексты связаны в граф. Переход происходит при выполнении условия `tcond` (transition condition). Нода графа хранит контекст и словарь переходов:

```cpp
struct contextNode
{
	std::unordered_map<tcond, contextNode*> links;
	renderContext* context;
	std::string name;
	~contextNode();
};
```

Ключ словаря — условие перехода, значение — нода, в которую нужно перейти. Граф хранит текущую и предыдущую ноды, поэтому из меню можно вернуться туда, откуда пришли.

## Главный цикл

![Фазы кадра](../../assets/frame-loop.png)

Метод `engine::run` сначала вызывает `setup`, затем в бесконечном цикле считает `frameDuration` и выполняет четыре фазы:

1. `getUserInput` — записать состояние клавиш и мыши в `userin`;
2. `handleInput` — вызвать `handler` текущего контекста;
3. `contextGraphTraverse` — проверить условия переходов;
4. `renderCurrentContext` — вызвать `render` текущего контекста.

Цикл завершается, когда `currentNode` становится `nullptr` — так работает кнопка EXIT.

## Ввод пользователя

Состояние клавиш читается через `GetAsyncKeyState`:

```cpp
bool isKeyPressed(int vk_code)
{
	return (GetAsyncKeyState(vk_code) & 0x8000) != 0;
}
```

Ввод записывается в структуру `userin` (`wPressed`, `aPressed`, `spacePressed`, `escPressed` и т. д.). О клавишах игры читайте в разделе [управление](../../tetris/controls/).
