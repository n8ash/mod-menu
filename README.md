# My Game Mod Menu

Мод-меню (ESP + Aim Assist) для **моей собственной** Unity-игры.

## Требования
- Unity 2021.3+ (URP или Built-in)
- C#

## Установка
1. Скопируй папку `Assets/Scripts/ModMenu` в свой проект.
2. Создай пустой GameObject `ModMenu` и добавь компоненты:
   - `EnemyRegistry`
   - `ESP` (перетащи Main Camera в поле `cam`)
   - `AimAssist` (перетащи Main Camera, выставь `wallsMask` на слой стен)
   - `ModMenu` (свяжи поля `esp` и `aim`)
3. На скрипте врага: `EnemyRegistry.Instance.Register(transform);`
4. Запусти — меню откроется по клавише `Insert`.

## Настройки
| Параметр | Описание |
|---|---|
| Max Angle | Конус захвата aim assist (градусы) |
| Smooth | Скорость доводки камеры |

## Лицензия
MIT (или твоя).
