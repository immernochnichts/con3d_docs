# Контекст игры

![Синхронизация состояния и сцены](../../assets/tetris-sync.png)

Состояние тетриса хранит структура `tetrisContext`, унаследованная от `renderContext`:

```cpp
struct tetrisContext : renderContext
{
	cam camera;
	scene s;
	u_char** grid; // empty grid cells are assumed to equal 0
	u_char gridW;
	u_char gridH;
	u_char currentLevel;
	uint32_t score;
	tile* currentTile = nullptr;
	tile* nextTile = nullptr;
	float fallingSpeed = 1.0;
	float userInputSpeed = 8.0;
	bool gameOver = false;

	// ... методы
	v3 mapTopLeftOrigin = { 20, 0, 40 };
	std::unordered_map<coord2, mesh*> pos_block;
};
```

## Поля

| Поле | Смысл |
|------|-------|
| `camera`, `s` | камера и сцена для 3D-рендера |
| `grid`, `gridW`, `gridH` | внутреннее состояние карты, её ширина и высота |
| `currentLevel`, `score` | уровень и очки |
| `currentTile`, `nextTile` | текущая и следующая фигуры |
| `fallingSpeed` | скорость пассивного падения |
| `userInputSpeed` | как часто считывается ввод игрока |
| `gameOver` | игра окончена |

## Методы

- `validatePos` — можно ли поставить фигуру в позицию с таким поворотом;
- `pushTileOnGrid` / `eraseTileFromGrid` — поместить фигуру на карту или удалить;
- `updateTile` — переместить или повернуть фигуру, если новая позиция допустима;
- `clearRows` — убрать заполненные строки, внутри использует `moveRows`;
- `moveRows` — сдвинуть строки вниз на место очищенных;
- `reset` — начать игру заново (кнопка RESTART).

## Синхронизация с 3D-сценой

Поле `mapTopLeftOrigin` задаёт начало координат карты в 3D-пространстве. Словарь `pos_block` хранит, какие меши-блоки стоят в сцене и на каких позициях. Методы `placeBlockOnSceneGrid` и `eraseBlockFromSceneGrid` добавляют и убирают блоки.

Благодаря этому логика игры вообще не знает о 3D: она работает с массивом, а сцена «догоняет» его состояние.

## Рендер

```cpp
void tetrisContext::render()
{
	RENDER_RAYCASTING(this->sc, this->camera, this->s, this->mode);

	WRITE_TEXT(sc, { (int16_t)(32 * sc.w / 50), (int16_t)(5 * sc.h / 6) }, "SCORE:");
	WRITE_TEXT(sc, { (int16_t)(32 * sc.w / 50), (int16_t)(4 * sc.h / 6) }, std::to_string(this->score));
	// ... уровень и надпись NEXT TILE

	if (gameOver)
	{
		WRITE_TEXT(sc, { (int16_t)(4 * sc.w / 10), (int16_t)(sc.h / 2) }, "GAME OVER", red);
	}

	sc.update();
}
```

Сначала вызывается `RENDER_RAYCASTING` (см. [рейкастинг](../../engine/rendering/)), затем поверх кадра пишется текст, и буфер выводится в консоль методом `sc.update()`.

## Очки и уровни

После приземления фигуры начисляется `rowsCleared * 400 + 50 + currentLevel * 5` очков. При росте счёта растут уровень, скорость падения и скорость ввода — каждый раз на 0,5. Управление описано на отдельной странице: [клавиши](../controls/).
