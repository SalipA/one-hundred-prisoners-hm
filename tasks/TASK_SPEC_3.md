# TASK_SPEC_3 — Режим анимации одного прогона

## goal
Оживить сцену: на Canvas рисуется сетка из N ящиков, и по нажатию «Старт» пошагово
проигрывается один прогон выбранной стратегии — узник открывает ящики по своей цепочке,
текущий цикл подсвечивается, найденный свой номер отмечается. Контролы Старт/Пауза/Шаг/Сброс
и регулятор скорости управляют воспроизведением. По завершении показывается исход прогона
(спаслись все / провал у конкретного узника).

## permission mode
`acceptEdits` — этап правит один файл `index.html` (рендер и обработчики) и добавляет одну
чистую функцию в модуль ядра; изменения локальные и предсказуемые, деструктивных операций нет.

## current behavior
`index.html` содержит рабочее ядро `window.Sim` и каркас UI, но контролы не связаны с
логикой: Canvas показывает статичную заглушку «СЦЕНА · ЭТАП 1», кнопки и слайдер скорости
ничего не делают.

## desired behavior
В модуль ядра добавлена чистая функция `buildRunPlan(boxes, strategy, rng)` → `{ limit,
paths, success, failedPrisoner }`, где `paths[p] = { prisoner, boxes:[...], found }` — путь
открытых ящиков узника. В UI появляется конечный автомат анимации (`idle/running/paused/done`):
«Старт» запускает новый прогон или возобновляет паузу, «Пауза» останавливает, «Шаг» открывает
один следующий ящик и встаёт на паузу, «Сброс» строит новую раскладку и возвращает в `idle`.
Рендер на Canvas рисует сетку ящиков, подсвечивает текущий открываемый ящик и цепочку/цикл
активного узника, отмечает найденный свой номер и уже пройденные ящики, а также выводит HUD
(стратегия, номер узника, открыто/лимит, исход). Слайдер скорости меняет задержку между шагами;
смена стратегии или N выполняет сброс. Функции ядра остаются чистыми и без DOM.

## review checklist
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const rng=Sim.mulberry32(3);let ok=true;for(let i=0;i<40;i++){const b=Sim.makeLayout(30,rng);const pl=Sim.buildRunPlan(b,'cycles');if(pl.success!==(Sim.maxCycleLength(b)<=15)){ok=false;break;}for(const p of pl.paths){const path=Sim.followCycles(b,p.prisoner,pl.limit);if(JSON.stringify(path)!==JSON.stringify(p.boxes)){ok=false;break;}}}console.log('plan-cycles-ok',ok);process.exit(ok?0:1)"` — план стратегии циклов согласован с инвариантом и с `followCycles`.
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const b=Sim.makeLayout(16,Sim.mulberry32(5));const a=Sim.buildRunPlan(b,'random',Sim.mulberry32(8));const c=Sim.buildRunPlan(b,'random',Sim.mulberry32(8));const det=JSON.stringify(a)===JSON.stringify(c);const bounded=a.paths.every(p=>p.boxes.length<=a.limit&&new Set(p.boxes).size===p.boxes.length);console.log('plan-random-ok',det&&bounded);process.exit(det&&bounded?0:1)"` — план слепого перебора детерминирован при равном сиде, пути в пределах лимита и без повторов.
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];new Function(s);console.log('script-syntax-ok')"` — весь `<script>` синтаксически корректен.
- `grep -Eo "(startBtn|pauseBtn|stepBtn|resetBtn|strategySelect|nSlider|speedSlider)\.addEventListener" index.html | sort -u` — контролы анимации связаны обработчиками (ожидаем все 7).
- `grep -Eoc "requestAnimationFrame|setTimeout|setInterval" index.html` — присутствует таймерный цикл анимации (ожидаем ≥1).
- `grep -c "СЦЕНА · ЭТАП 1" index.html` — статичная заглушка этапа 1 удалена (ожидаем 0).
- Открыть `index.html` в браузере: выбрать стратегию, нажать «Старт» — видно пошаговое открытие ящиков вдоль цепочки, цикл подсвечивается; «Пауза»/«Шаг»/«Сброс» и слайдер скорости работают; по завершении показан исход.
