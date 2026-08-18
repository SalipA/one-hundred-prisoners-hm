# TASK_SPEC_4 — Режим Monte-Carlo и статистика

## goal
Добавить пакетный режим: кнопка запускает прогон `runs` игр (слайдер ПРОГОНОВ) при текущем
N сразу для обеих стратегий, а на экране появляются счётчики общего успеха и наглядный
столбчатый график сравнения. Разрыв ≈31% (стратегия циклов) против ≈0% (слепой перебор)
должен бросаться в глаза. Прогон идёт порциями с живым обновлением прогресса, не блокируя
страницу.

## permission mode
`acceptEdits` — этап правит один файл `index.html` (новая секция, стили, обработчик и одна
чистая функция ядра); изменения локальные и предсказуемые, деструктивных операций нет.

## current behavior
Реализованы режим анимации одного прогона и блоки описания алгоритмов. Слайдер ПРОГОНОВ
только показывает значение и ни на что не влияет; пакетной статистики и графика нет.

## desired behavior
В модуль ядра добавлена чистая `monteCarloBoth(n, runs, rng)` →
`{ runs, cycles:{success,rate}, random:{success,rate} }`. В UI появляется секция Monte-Carlo:
кнопка запуска, индикатор прогресса, счётчики «процент (успехов/всего)» и два столбца
(циклы — золото, слепой перебор — красный) с шириной по доле успеха. Прогон выполняется
порциями через `setTimeout`, счётчики и столбцы обновляются вживую, кнопка блокируется на
время прогона; берутся текущие N и число прогонов из слайдеров. В секции есть текстовое
описание метода Монте-Карло (`.mc-desc`). Страница перекомпонована в две колонки
(`.layout`): на десктопе (`@media min-width:900px and min-height:700px`) всё умещается в один
экран без прокрутки (сцена+контролы слева, описания+Monte-Carlo справа), на узких/низких
экранах сохраняется обычный вертикальный поток. Функции ядра остаются чистыми и без DOM.

## review checklist
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const r=Sim.monteCarloBoth(100,3000,Sim.mulberry32(11));const ok=r.runs===3000&&r.cycles.success<=3000&&r.random.success<=3000&&r.cycles.rate>0.25&&r.cycles.rate<0.37&&r.random.rate<0.01;console.log('mc-both',r.cycles.rate.toFixed(3),r.random.rate.toFixed(3),ok);process.exit(ok?0:1)"` — пакетный прогон обеих стратегий даёт заметный разрыв и корректную структуру.
- `node -e "const fs=require('fs');const t=fs.readFileSync('index.html','utf8').match(/==CORE-START==([\s\S]*?)==CORE-END==/)[1];const Sim=new Function(t+'\nreturn Sim;')();const a=Sim.monteCarloBoth(50,500,Sim.mulberry32(4));const b=Sim.monteCarloBoth(50,500,Sim.mulberry32(4));console.log('det',JSON.stringify(a)===JSON.stringify(b));process.exit(JSON.stringify(a)===JSON.stringify(b)?0:1)"` — при равном сиде результат детерминирован.
- `node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];new Function(s);console.log('script-syntax-ok')"` — весь `<script>` синтаксически корректен.
- `grep -Eo 'id="(mcRunBtn|mcProgress|cyclesFill|randomFill|cyclesStat|randomStat)"' index.html | sort -u` — присутствуют все узлы секции Monte-Carlo (ожидаем 6).
- `grep -Eoc 'mcRunBtn\.addEventListener|runsSlider\.value' index.html` — кнопка обработана и число прогонов берётся из слайдера (ожидаем ≥2).
- `grep -Eoc 'class="mc-desc"|@media \(min-width: 900px\) and \(min-height: 700px\)' index.html` — есть описание метода и десктоп-медиазапрос одной страницы (ожидаем 2).
- `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --window-size=1366,768 --screenshot=/tmp/ohp_check.png "file://$PWD/index.html" >/dev/null 2>&1; test -f /tmp/ohp_check.png && echo shot-ok` — рендер десктоп-страницы для визуальной проверки «один экран без прокрутки»; на снимке сцена, контролы, описания и Monte-Carlo видны целиком, ничего не обрезано.
- Открыть `index.html` в браузере, нажать «ПРОГНАТЬ MONTE-CARLO»: прогресс растёт, столбец циклов доходит до ≈31%, столбец слепого перебора остаётся у ≈0%, счётчики показывают успехов/всего; кнопка блокируется на время и разблокируется по завершении.
