# TASK_SPEC_2 — Ядро симуляции (логика)

## goal
Добавить в `index.html` самодостаточный модуль ядра (чистые функции без обращения к DOM),
реализующий: случайную раскладку номеров по ящикам, стратегию циклов, слепой случайный
перебор и проверку «спаслись все». Модуль экспонируется как `window.Sim` и возвращает
корректный исход одиночного прогона для обеих стратегий. Каркас UI этапа 1 остаётся
рабочим и не затрагивается по существу.

## permission mode
`acceptEdits` — этап правит один файл `index.html` (добавление секции скрипта); изменения
локальные и предсказуемые, деструктивных операций нет.

## current behavior
`index.html` содержит только каркас UI (сцена-заглушка на Canvas и неактивные контролы).
Игровой логики нет: глобального `window.Sim` не существует, вычислить исход прогона
нельзя.

## desired behavior
В `<script>` добавлен модуль ядра между маркерами `// ==CORE-START==` и `// ==CORE-END==`,
оформленный как IIFE `const Sim = (function(){ ... return {...}; })();` и присваиваемый
в `window.Sim`. Модуль содержит: сид-РНГ `mulberry32(seed)`; `makeLayout(n, rng)` —
случайную перестановку `0..n-1`; `decomposeCycles(boxes)` и `maxCycleLength(boxes)`;
`followCycles(boxes, prisoner, limit)` — путь открытых ящиков; `prisonerSurvivesCycles`
и `prisonerSurvivesRandom(boxes, prisoner, limit, rng)`; `runOnce(boxes, strategy, rng)`
и `simulate(n, strategy, rng)` — исход `{ success, ... }`; `monteCarlo(n, strategy, runs, rng)`
— доля успешных прогонов. Все функции чистые (лимит по умолчанию `floor(n/2)`), не
обращаются к DOM; каркас UI остаётся рабочим.

## review checklist
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const b=Sim.makeLayout(100,Sim.mulberry32(1));const ok=b.length===100&&new Set(b).size===100&&Math.min(...b)===0&&Math.max(...b)===99;console.log('perm-ok',ok);process.exit(ok?0:1)"` — `makeLayout` возвращает валидную перестановку 0..99.
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const lo=[1,2,3,4,0,6,7,8,9,5];const hi=[1,2,3,4,5,6,7,8,9,0];const ok=Sim.runOnce(lo,'cycles').success===true&&Sim.runOnce(hi,'cycles').success===false;console.log('cycles-ok',ok);process.exit(ok?0:1)"` — стратегия циклов: успех при макс. цикле ≤ N/2 и провал при длинном цикле.
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const b=Sim.makeLayout(20,Sim.mulberry32(7));const survAll=b.every((_,p)=>Sim.prisonerSurvivesRandom(b,p,20,Sim.mulberry32(p)));const det=Sim.runOnce(b,'random',Sim.mulberry32(9)).success===Sim.runOnce(b,'random',Sim.mulberry32(9)).success;console.log('random-ok',survAll&&det);process.exit(survAll&&det?0:1)"` — слепой перебор: при лимите=N спасаются все, при равном сиде результат детерминирован.
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const rng=Sim.mulberry32(42);let ok=true;for(let i=0;i<50;i++){const b=Sim.makeLayout(50,rng);if(Sim.runOnce(b,'cycles').success!==(Sim.maxCycleLength(b)<=25)){ok=false;break;}}console.log('invariant-ok',ok);process.exit(ok?0:1)"` — исход стратегии циклов согласован с инвариантом «макс. цикл ≤ N/2».
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const c=Sim.monteCarlo(100,'cycles',3000,Sim.mulberry32(2024));const r=Sim.monteCarlo(100,'random',3000,Sim.mulberry32(2025));console.log('cycles',c.toFixed(3),'random',r.toFixed(3));const ok=c>0.25&&c<0.37&&r<0.01;process.exit(ok?0:1)"` — разрыв в шансах виден: циклы ≈0.31, слепой перебор ≈0.
- `grep -c 'window.Sim' index.html` — модуль экспонируется как `window.Sim` (ожидаем ≥1).
- Открыть `index.html` в браузере, в консоли выполнить `Sim.monteCarlo(100,'cycles',2000,Sim.mulberry32(1))` — вернётся число около 0.31; каркас UI и сцена-заглушка отображаются как прежде.
