# Освещение и шейдеры

![Шкала яркости](../../../assets/ascii-shading.png)

Когда луч пересёк объект, информацию о пересечении (`hitInfo`) получает шейдер. По умолчанию это `lightingShader`: он принимает `hitInfo` и сцену и возвращает один символ `CHAR_INFO` — символ `wchar_t` с цветом.

## Модель освещения

Реализована простая **диффузная модель** (по Ламберту) с фоновым светом:

- `scene::ambient` — эмбиент, минимальная яркость сцены;
- `pointLight` — точечные источники с интенсивностью и позицией;
- ослабление с расстоянием: `1 / (1 + 0.1·d + 0.01·d²)`;
- **тени**: от точки к источнику света выпускается теневой луч;
- **двустороннее освещение**: если нормаль смотрит от камеры, она переворачивается.

## Код шейдера

Фрагмент, который переводит яркость в символ:

```cpp
float brightness = totalLight;
brightness = (brightness > 1.0f) ? 1.0f : ((brightness < 0.0f) ? 0.0f : brightness);

CHAR_INFO pixel = makeChar(L' ', info.hitObject->getMaterial().baseChar.Attributes);

if (brightness < 0.05f)      pixel = makeChar(L' ', attr);
else if (brightness < 0.2f)  pixel = makeChar(L'.', attr);
else if (brightness < 0.4f)  pixel = makeChar(L':', attr);
else if (brightness < 0.8f)  pixel = makeChar(L'*', attr);
else                         pixel = info.hitObject->getMaterial().baseChar;
```

Здесь `attr` — цвет материала объекта. Самые освещённые участки рисуются символом материала `baseChar` (по умолчанию `#`).

## Материал

```cpp
struct material
{
	float diffuseCoef = 1.0f;
	float ambientCoef = 1.0f;
	CHAR_INFO baseChar = makeChar(L'#');
};
```

Чтобы покрасить объект, задайте материал методом `setMaterial`. Например, красная сфера из тетриса:

```cpp
mapOrigin->setMaterial({ 1.0, 1.0, makeChar(L'@', FOREGROUND_RED | FOREGROUND_INTENSITY) });
```

## Другие шейдеры

Для отладки есть `faceOrientationShader` и `shadowShader`; они включаются через `debugMode`, см. раздел [рейкастинг](../). Идеи по улучшению освещения собраны на странице [что можно добавить](../../../future/).
