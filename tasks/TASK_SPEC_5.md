# TASK_SPEC_5 — Интерактивные параметры и связка

## goal
Отполировать связку контролов между режимами, чтобы параметры были согласованы и нельзя
было получить неконсистентное состояние. На время работающей анимации или прогона
Monte-Carlo слайдеры N/ПРОГОНОВ и переключатель стратегии блокируются, а несовместимые
кнопки — по состоянию. Смена N обнуляет результаты Monte-Carlo (устаревшие доли для другого
N не показываются). Скорость доступна всегда.

## permission mode
`acceptEdits` — этап правит один файл `index.html` (обработчики и синхронизация доступности
контролов); изменения локальные и предсказуемые, деструктивных операций нет.

## current behavior
Контролы уже связаны с логикой (стратегия, скорость, N, число прогонов, кнопки анимации,
Monte-Carlo). Но во время анимации и Monte-Carlo параметры можно менять, а результаты
Monte-Carlo не сбрасываются при смене N — на экране остаются доли, посчитанные для другого N.

## desired behavior
Единая функция `updateButtons()` выставляет доступность всех контролов по состояниям
`anim.state` и `mc.running`: при работающей анимации или прогоне Monte-Carlo слайдеры N и
ПРОГОНОВ, переключатель стратегии и обе «пусковые» кнопки заблокированы; ПАУЗА активна только
во время анимации; Сброс заблокирован во время Monte-Carlo; скорость доступна всегда. Функция
`mcReset()` обнуляет столбцы, счётчики и статус (с текущим N) и вызывается при смене N вместе
со сбросом анимации. Monte-Carlo нельзя запустить поверх идущей анимации и наоборот. Логика
ядра не меняется; функции остаются чистыми и без DOM.

## review checklist
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];new Function(s);console.log('script-syntax-ok')"` — весь `<script>` синтаксически корректен.
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];const noop=()=>{};const cx=new Proxy({},{get:()=>noop});const mk=v=>({value:v||'',textContent:'',disabled:false,style:{},classList:{toggle(){},has(){}},_h:{},addEventListener(t,f){this._h[t]=f;},getContext:()=>cx,getBoundingClientRect:()=>({width:700,height:360}),width:820,height:420});const els={},dv={nSlider:'100',runsSlider:'600',speedSlider:'5',strategySelect:'cycles'};const document={getElementById:id=>els[id]||(els[id]=mk(dv[id]))};const window={addEventListener(){}};const q=[];const setTimeout=f=>{q.push(f);return 1};const clearTimeout=()=>{};new Function('document','window','setTimeout','clearTimeout',s)(document,window,setTimeout,clearTimeout);els.mcRunBtn._h.click();const busy=els.nSlider.disabled&&els.strategySelect.disabled&&els.mcRunBtn.disabled;let g=0;while(q.length){if(++g>1e6)throw'x';q.shift()()}const free=!els.nSlider.disabled&&!els.mcRunBtn.disabled;els.nSlider.value='30';els.nSlider._h.change();const reset=els.cyclesStat.textContent==='0.0% (0/0)'&&/N=30/.test(els.mcProgress.textContent);console.log('mc-lock',busy,'free',free,'n-reset',reset);process.exit(busy&&free&&reset?0:1)"` — Monte-Carlo блокирует ввод на время прогона, разблокирует после, а смена N обнуляет результаты.
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];const noop=()=>{};const cx=new Proxy({},{get:()=>noop});const mk=v=>({value:v||'',textContent:'',disabled:false,style:{},classList:{toggle(){},has(){}},_h:{},addEventListener(t,f){this._h[t]=f;},getContext:()=>cx,getBoundingClientRect:()=>({width:700,height:360}),width:820,height:420});const els={},dv={nSlider:'100',runsSlider:'600',speedSlider:'5',strategySelect:'cycles'};const document={getElementById:id=>els[id]||(els[id]=mk(dv[id]))};const window={addEventListener(){}};const q=[];const setTimeout=f=>{q.push(f);return 1};const clearTimeout=()=>{};new Function('document','window','setTimeout','clearTimeout',s)(document,window,setTimeout,clearTimeout);els.startBtn._h.click();const busy=els.nSlider.disabled&&els.strategySelect.disabled&&els.runsSlider.disabled&&els.mcRunBtn.disabled&&!els.pauseBtn.disabled;let g=0;while(q.length){if(++g>1e6)throw'x';q.shift()()}const free=!els.nSlider.disabled&&!els.mcRunBtn.disabled&&!els.startBtn.disabled;console.log('anim-lock',busy,'free',free);process.exit(busy&&free?0:1)"` — анимация блокирует слайдеры и кнопку Monte-Carlo (ПАУЗА активна), после завершения всё разблокировано.
- `grep -Eoc 'ui.nSlider.disabled|ui.strategySelect.disabled|ui.runsSlider.disabled' index.html` — блокировка параметров реализована (ожидаем 3).
- Открыть `index.html`: запустить анимацию — слайдеры N/ПРОГОНОВ и стратегия недоступны, кнопка Monte-Carlo тоже; на паузе/сбросе снова доступны. Прогнать Monte-Carlo — ввод заблокирован до конца. Сдвинуть N — столбцы и счётчики Monte-Carlo обнуляются.
