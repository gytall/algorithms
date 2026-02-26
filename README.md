# Computational Methods and Data Structures

Коллекция реализаций алгоритмов и структур данных для численных методов, интерполяции, аппроксимации и вычислительной геометрии.

## Содержание

- **Аппроксимация и линеаризация** - методы наименьших квадратов, линеаризация нелинейных зависимостей
- **Интерполяция** - полиномиальная интерполяция, рациональные функции Беррута
- **Структуры данных** - бинарные деревья, двоичные кучи, N-арные деревья
- **Вычислительная геометрия** - алгоритмы для работы с геометрическими объектами

## Структура проекта

```
.
├── approximation_and_linearization.ipynb  # Аппроксимация и линеаризация
├── interpolation_polynomials.ipynb        # Интерполяционные полиномы
├── berrut_interpolation.ipynb             # Интерполяция Беррута
├── binary_trees.ipynb                     # Бинарные деревья поиска
├── trees_and_binary_heap.ipynb            # Деревья и двоичная куча
├── computational_geometry.ipynb            # Вычислительная геометрия
└── docs/                                   # Подробная документация
```

## Требования

- Python 3.8+
- NumPy
- Matplotlib
- Jupyter Notebook

## Установка

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows

pip install numpy matplotlib jupyter
```

## Использование

Откройте нужный Jupyter Notebook для изучения конкретного алгоритма или метода.

Подробная документация доступна в директории `docs/`.
