# TASK_SPEC_6 — Финальная полировка и README

## goal
Завершить проект: устранить горизонтальную прокрутку на мобильных ширинах (адаптивные
заголовок, легенда и кнопки), добавить мелкие ретро-детали и создать `README.md` на русском
с описанием парадокса, стратегий, режимов, управления и инструкцией запуска. После этапа
приложение выглядит опрятно и на десктопе, и на телефоне, а репозиторий имеет документацию.

## permission mode
`acceptEdits` — этап правит `index.html` (адаптивные стили) и создаёт `README.md`; изменения
локальные и предсказуемые, деструктивных операций нет.

## current behavior
Приложение функционально завершено (этапы 1–5). На узких экранах (~390px) заголовок,
легенда и ряд кнопок выходят за границу вьюпорта — появляется горизонтальная прокрутка.
`README.md` в проекте отсутствует.

## desired behavior
На мобильных ширинах контент умещается без горизонтальной прокрутки: заголовок масштабируется
и переносится, легенда и кнопки переносятся по строкам, ни один элемент не шире вьюпорта
(добавлен медиазапрос для узких экранов; как страховка — `overflow-x: hidden`). Добавлены
мелкие ретро-детали (например, `<meta name="description">`). Режим Monte-Carlo сделан
понятнее: переключатель подписан как относящийся к анимации, в описании указано, что
сравниваются обе стратегии независимо от переключателя, а после прогона выводится строка-итог
со счётом по обеим стратегиям; при нулевом результате перебора поясняется, что это ожидаемо
`(1/2)^N`, а не сбой. В корне проекта есть `README.md`
на русском: суть парадокса «100 узников», две стратегии и разрыв шансов (≈31% против ≈0%),
два режима (анимация одного прогона и пакетный Monte-Carlo), описание управления и инструкция
запуска (открыть `index.html` в браузере, без сборки и зависимостей).

## review checklist
- `test -f README.md && echo OK` — файл README создан.
- `grep -Eic 'парадокс|стратег|цикл|monte|запуск' README.md` — README содержит ключевые темы (ожидаем ≥5).
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];new Function(s);console.log('script-syntax-ok')"` — `<script>` синтаксически корректен (логика не задета).
- `grep -Eoc '@media \(max-width: 640px\)|overflow-x: hidden|meta name="description"' index.html` — есть адаптивный медиазапрос, страховка от горизонтального скролла и meta-описание (ожидаем 3).
- `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --window-size=390,844 --screenshot=/tmp/ohp_mobile.png "file://$PWD/index.html" >/dev/null 2>&1; test -f /tmp/ohp_mobile.png && echo shot-ok` — рендер мобильной ширины; на снимке заголовок, легенда, кнопки и панели видны целиком, ничего не срезано по правому краю.
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];const noop=()=>{};const cx=new Proxy({},{get:()=>noop});const mk=v=>({value:v||'',textContent:'',innerHTML:'',disabled:false,style:{},classList:{toggle(){},has(){}},_h:{},addEventListener(t,f){this._h[t]=f;},getContext:()=>cx,getBoundingClientRect:()=>({width:700,height:360}),width:820,height:420});const els={},dv={nSlider:'100',runsSlider:'1000',speedSlider:'5',strategySelect:'cycles'};const document={getElementById:id=>els[id]||(els[id]=mk(dv[id]))};const window={addEventListener(){}};const q=[];const setTimeout=f=>{q.push(f);return 1};const clearTimeout=()=>{};new Function('document','window','setTimeout','clearTimeout',s)(document,window,setTimeout,clearTimeout);els.mcRunBtn._h.click();let g=0;while(q.length){if(++g>2e6)throw'x';q.shift()()}const v=els.mcVerdict.innerHTML;const ok=/циклы/.test(v)&&/перебор/.test(v)&&/1\/2\)\^N/.test(v);console.log('verdict-ok',ok);process.exit(ok?0:1)"` — после прогона при N=100 строка-итог содержит счёт по обеим стратегиям и пояснение нулевого перебора.
- Открыть `index.html` на десктопе и в узком окне (~390px): на десктопе — прежняя одностраничная раскладка; на телефоне — вертикальный поток без горизонтальной прокрутки, всё читается.
