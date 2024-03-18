## Варианты HW ускорителей для AI-браузера:
- **GPU**
- **SIMD**
- **MLIR** (custom designed AI-chip).


***

## **MLIR**

- ### **R&D**: [GIR ASIP для MLIR](https://github.com/my-crypto-datascience-portfolio/ai_powered_browser/wiki/MLIR_Global_IR_ASIP)

***

## **SIMD и AVX**

**Сколько векторных (SIMD) инструкций использует Chromium (Chrome) сейчас**: [[**Векторные инструкции в Chromium**](https://github.com/my-crypto-datascience-portfolio/ai_powered_browser/wiki/Chromium-and-SIMD-Instructions)]

Рассмотрим варианты ускорения на AVX векторах для ML

- ### RNN ускорение на AVX-512

[**Оптимизация RNN на AVX-512**](https://github.com/my-crypto-datascience-portfolio/ai_powered_browser/wiki/Deep-Learning-RNN-on-AVX%E2%80%90512)

- ### Сравнение изображений
Метод **SIMD** подходит для ускорения вычислений метрик сравнения картинок. Т.е. превращения картинок в вектора с мерой похожести.

Рассмотрим пример **классификации рекламных баннеров** для этой задачи.

***


