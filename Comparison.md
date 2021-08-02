## 📖 Preamble
Performance has been measured using [this script](https://github.com/crayon-js/crayon/blob/main/test/benchmark.ts) with 1000 iterations and 3000 repeats. <br />
Remember that tests were done on my PC which is not speed demon. <br />
If you would run this script raw numbers could be different but overall *Base* shouldn't. <br />
If you have encountered any error in performance measurement please open issue.

**Base** - difference in percent of performance as to `crayon.js`, higher = better <br />
**ops/s** - operations per second, higher = better
<br />

## ⏱️ Performance
#### 🔗 Chaining performance

| 📦 Package  | 🔧 Ops/s | 📊 Base | 🔧 Cached ops/s | 📊 Cached Base |
|-------------|----------|---------|------------------|----------------|
| Crayon      | 520290   | 0%      | 1728110          | 0%             |
| Chalk       | 6993000  | 1244%   | 4518070          | 161%           |
| Ansi-colors | 307945   | -41%    | 1256280          | -28%           |
| Kleur       | 934580   | 79%     | -                | -46%           |

#### 📜 Literal templates performance

| 📦 Package | 🔧 Ops/s   | 📊 Base |
|------------|------------|---------|
| Crayon     | 63800      | 0%      |
| Chalk      | 48400      | -25%    |


## ⚖️ Package size
| 📦 Package  | Minified Package Size                                                                                                                                                                                                                                                                                                                                                                                                   |
|------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Crayon      | ![npm bundle size](https://img.shields.io/bundlephobia/min/crayon.js?label=📦%20crayon.js) <br /> <sup>+ optional packages: </sup> <br /> ![npm bundle size](https://img.shields.io/bundlephobia/min/@crayon.js/color-support?label=📦%20color-support) <br /> ![npm bundle size](https://img.shields.io/bundlephobia/min/@crayon.js/chalk-aliases?label=📦%20chalk-aliases) <br /> ![npm bundle size](https://img.shields.io/bundlephobia/min/@crayon.js/keywords?label=📦%20keywords) |
| Chalk       | ![npm bundle size](https://img.shields.io/bundlephobia/min/chalk?label=📦%20chalk)                                                                                                                                                                                                                                                                                                                                              |
| Ansi-colors | ![npm bundle size](https://img.shields.io/bundlephobia/min/ansi-colors?label=📦%20ansi-colors)                                                                                                                                                                                                                                                                                                                                        |
| Kleur       | ![npm bundle size](https://img.shields.io/bundlephobia/min/kleur?label=📦%20kleur)                                                                                                                                                                                                                                                                                                                                              |


## 🎁 Feature set
<table>
    <tr align="center">
        <th></th>
        <th>Crayon.js</th>
        <th>Chalk</th>
        <th>Ansi-colors</th>
        <th>Kleur</th>
    </tr>
    <tr align="center">
        <th>Color fallback <sub><sup>(conversion)</sup></sub></th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_multiplication_x: <br /> <sub><sup>(only using external libs)</sup></sub></th>
        <th>:heavy_multiplication_x: <br /> <sub><sup>(only using external libs)</sup></sub></th>
        <th>:heavy_multiplication_x: <br /> <sub><sup>(only using external libs)</sup></sub></th>
    </tr>
    <tr align="center">
        <th>Color support detection</th>
        <th>:heavy_check_mark:  <br /> <sub><sup>(using extension)</sup></sub></th>
        <th>:heavy_multiplication_x: <br /> <sub><sup>(only using external libs)</sup></sub></th>
        <th>:heavy_multiplication_x: <br /> <sub><sup>(only using external libs)</sup></sub></th>
        <th>:heavy_multiplication_x: <br /> <sub><sup>(only using external libs)</sup></sub></th>
    </tr>
    <tr align="center">
        <th>Atrributes <sub><sup>(Modifiers)</sup></sub></th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
    </tr>
    <tr align="center">
        <th>4bit <sub><sup>(16 colors)</sup></sub></th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
    </tr>
    <tr align="center">
        <th>8bit <sub><sup>(HighColor)</sup></sub></th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
    </tr>
    <tr align="center">
        <th>24bit <sub><sup>(TrueColor)</sup></sub></th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
    </tr>
    <tr align="center">
        <th>Doesn't extend prototype</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
    </tr>
    <tr align="center">
        <th>CSS Keywords</th>
        <th>:heavy_check_mark: <br /> <sub><sup>(using extension)</sup></sub></th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
    </tr>
    <tr align="center">
        <th>Nested styling</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark:</th>
    </tr>
    <tr align="center">
        <th>Literal templates</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_check_mark: <br /> <sub><sup>(using extension)</sup></sub></th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
    </tr>
    <tr align="center">
        <th>Easily expandable</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
    </tr>
    <tr align="center">
        <th>Full Typescript/<br />Autocompletion support</th>
        <th>:heavy_check_mark:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
        <th>:heavy_multiplication_x:</th>
    </tr>
</table>