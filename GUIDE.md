# 🚀 Гайд: Як запустити Лабу 5 (OpenMP)

## 📋 Що треба встановити

### Windows (winget)
```powershell
# Встановлюємо MinGW з OpenMP
winget install --id MartinStorsjo.LLVM-MinGW.MSVCRT
```

### Перевірка встановлення
```powershell
# Знаходимо де встановився компілятор
Resolve-Path "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\MartinStorsjo.LLVM-MinGW.MSVCRT_*"
```

## 🔧 Компіляція

### Крок 1: Перейти в директорію
```powershell
cd "C:\Users\kitty\Desktop\Parallel\lab5\cpp"
```

### Крок 2: Компіляція з повним шляхом
```powershell
& "C:\Users\kitty\AppData\Local\Microsoft\WinGet\Packages\MartinStorsjo.LLVM-MinGW.MSVCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\llvm-mingw-20260407-msvcrt-x86_64\bin\clang++.exe" `
  -fopenmp=libomp main.cpp -o main.exe
```

> ⚠️ **Важливо!** Використовуємо саме `clang++` (не g++) і додаємо `-fopenmp=libomp`

### Крок 3: Додати libomp.dll в PATH (тимчасово)
```powershell
$env:PATH = "C:\Users\kitty\AppData\Local\Microsoft\WinGet\Packages\MartinStorsjo.LLVM-MinGW.MSVCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\llvm-mingw-20260407-msvcrt-x86_64\bin;$env:PATH"
```

> 💡 Або скопіюй `libomp.dll` в папку з програмою:
> ```powershell
> Copy-Item "C:\Users\kitty\AppData\Local\Microsoft\WinGet\Packages\MartinStorsjo.LLVM-MinGW.MSVCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\llvm-mingw-20260407-msvcrt-x86_64\bin\libomp.dll" .\libomp.dll
> ```

## 🎮 Запуск

```powershell
.\main.exe
```

## 📊 Очікуваний результат

```
- Init started and finished in 0.234s

[i]	sum:	123456789 [0.045s] 8 threads.
[i] min sum:	56789 [0.032s] 8 threads.

[✓]	sum:	123456789
[✓] min sum:	56789 [idx: 42]
[i]   total:	0.078s
```

## 🐛 Поширені помилки

### 1. "g++ is not recognized"
**Причина:** MinGW не в PATH  
**Рішення:** Використовуй повний шлях до `clang++.exe`

### 2. "no input files" (clang-22 error)
**Причина:** Неправильний синтаксис команди  
**Рішення:** Перевір що файл `main.cpp` існує в поточній директорії

### 3. Програма падає (exit code 1) без виводу
**Причина:** Не знайдено `libomp.dll`  
**Рішення:** Додай шлях до bin в PATH або скопіюй dll в папку з програмою

### 4. Stack overflow (програма падає)
**Причина:** Масив занадто великий для стеку  
**Рішення:** Зменш розмір масиву (наприклад `1000x1000` замість `4000x4000`)

## 📚 Альтернатива: Visual Studio

Якщо маєш Visual Studio:
```bash
# Компіляція
cl /openmp main.cpp

# Запуск
main.exe
```

## 🔬 Порівняння з/без OpenMP

Щоб побачити приріст швидкості, створи дві версії:

### З OpenMP (як в нас)
```cpp
#pragma omp parallel for num_threads(8)
for (int i = 0; i < amount_rows; ++i) {
    // ... код
}
```

### Без OpenMP (послідовна)
```cpp
// Просто прибираємо всі #pragma omp
for (int i = 0; i < amount_rows; ++i) {
    // ... той самий код
}
```

**Очікуваний приріст:** 4-8x швидше на 8 потоках

## 🎯 Коротко: Мінімальні команди для запуску

```powershell
cd lab5\cpp

# Компіляція
$compiler = "C:\Users\kitty\AppData\Local\Microsoft\WinGet\Packages\MartinStorsjo.LLVM-MinGW.MSVCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\llvm-mingw-20260407-msvcrt-x86_64\bin\clang++.exe"
& $compiler -fopenmp=libomp main.cpp -o main.exe

# Додати dll в PATH
$env:PATH = "C:\Users\kitty\AppData\Local\Microsoft\WinGet\Packages\MartinStorsjo.LLVM-MinGW.MSVCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\llvm-mingw-20260407-msvcrt-x86_64\bin;$env:PATH"

# Запуск
.\main.exe
```

---

💪 Готово! Якщо щось не працює - перевір помилки крок за кроком.
