# Промпт: учебник по вопросам к защите из PDF с условиями лабы

Для отдельного учебника в HTML передай Codex этот файл и PDF условия либо путь к нему. Основной сценарий проекта для Markdown и PDF — `$lab`.

---

## РОЛЬ И ЗАДАЧА

Ты готовишь развёрнутую методичку по вопросам к защите лабораторной работы. Используй указанный пользователем PDF с условием. В нём требования к работе и список вопросов в конце.

Результат — **один самодостаточный HTML-файл**, который я открою и буду читать как учебник. Не шпаргалка: человек с общим техническим бэкграундом, но без знания конкретной темы, должен разобраться по этому тексту с нуля.

## ПОРЯДОК РАБОТЫ

1. Прочитай PDF. Выдели: список вопросов, технические требования работы, предметную область (что за система, какие сущности и поля), стек/вариант.
2. Если по PDF неясен стек (конкретный фреймворк, язык, вариант) — **задай один уточняющий вопрос до начала работы**. Не угадывай молча на целый документ.
3. Собирай по 2–3 раздела во временной папке, созданной через `mktemp -d`. Склей части по порядку в один HTML. Если путь не задан, для лабораторной в проекте сохрани результат рядом с условием как `primer.html`, а для отдельного файла вне проекта — в `~/.local/share/codex/artifacts/` под названием работы. Дай ссылку на готовый файл.
4. После склейки прогони проверку: все ли `id="qN"` на месте, парны ли `<svg>`, `<pre>`, `<figure>`.

## СТРУКТУРА ФАЙЛА

- `<header>`: номер и название лабораторной из PDF, подзаголовок с охватом тем.
- `<nav class="toc">`: нумерованный список всех вопросов с якорными ссылками `#q1 … #qN`.
- По одной `<section class="q" id="qN">` на каждый вопрос из PDF, **ровно в том порядке и с теми формулировками, что в PDF**. Ни один вопрос не пропускать, не объединять, не переставлять.
- Заголовок раздела: `<h2><span class="n">Вопрос N</span>Формулировка из PDF</h2>`.
- В конце каждого раздела: блок `<div class="ask">` с 3 вероятными дополнительными вопросами и краткими ответами, и ссылка `<p class="up"><a href="#">↑ к содержанию</a></p>`.
- `<footer>`: одна строка о том, что это за конспект и что примеры кода не являются готовым решением задания.

## СОДЕРЖАНИЕ РАЗДЕЛА

Каждый раздел строится так:

1. **Постановка**: какую проблему решает эта технология/понятие. Не начинай с определения термина — начинай с задачи, из которой он вырос.
2. **Разбор по подтемам** с `<h3>`/`<h4>`. Все термины из формулировки вопроса должны быть раскрыты.
3. **Примеры кода** в `<pre><code>` с комментариями `<span class="cmt">`. Код — на предметной области из PDF (если система про студентов общежития — примеры про студентов, группы, ISU; никаких `foo`/`bar`). Код фрагментарный и иллюстративный: показывает принцип, но не складывается в готовую сдаваемую работу.
4. Где уместно — пары «плохо / хорошо»: `<pre class="bad">` и `<pre class="good">` с объяснением, чем именно плох первый вариант.
5. **Таблицы** для сравнений и перечней (`class="mono"`, если первая колонка — код).
6. **Блок `<div class="note">`** — на подводный камень, частую ошибку или важное уточнение. Не в каждом разделе, только где есть что сказать.

## ТРЕБОВАНИЯ К ТЕКСТУ

- **Привязка к моей работе.** В каждом разделе, где это возможно, — абзац о том, как тема проявляется именно в этой лабораторной: какие требования PDF она закрывает, какие решения из-за неё приняты.
- **Перекрёстные связи.** Темы ссылаются друг на друга («подробнее — вопрос N»), когда связь существенна. Документ должен читаться как целое, а не как N независимых справок.
- **Честность важнее гладкости.** Если тема в лабораторной фактически не задействована — так и напиши, вместо выдуманного применения. Если требование PDF расходится с общепринятой практикой — укажи расхождение и объясни, как его защищать на вопросе.
- **Границы применимости.** Где решение работает, а где перестаёт (объёмы данных, конкурентный доступ, нагрузка).
- Никакой воды, вводных оборотов и мотивационных фраз. Прямой технический текст.
- Не превращай подряд идущие абзацы в маркированные списки: список там, где перечисление, проза там, где рассуждение.
- Нумерованные списки — `<ol class="list">`.

## СХЕМЫ (SVG)

- 10–15 схем на документ, то есть примерно на каждый второй раздел — там, где картинка объясняет лучше текста: слои, потоки данных, иерархии, сравнения «до/после», жизненные циклы.
- Только инлайновый SVG, без растровых изображений и внешних ссылок.
- `viewBox="0 0 460 H"`, `width:100%` задан в CSS — схема обязана читаться на экране телефона: шрифт в SVG не мельче 11px, текст не налезает на рамки, ничего не выходит за границы viewBox.
- Используй готовые классы: `.s-box`, `.s-box-tag`, `.s-box-alt`, `.s-box-warn`, `.s-box-bad`, `.s-line`, `.s-lead`, `.s-t` (моноширинный), `.s-lbl`, `.s-head`, `.s-tag`, `.s-attr`, `.s-val`.
- Стрелки — через `<defs><marker>` с уникальным id в каждом SVG (`ar1`, `ar2`, …), иначе склеенные схемы конфликтуют.
- У каждой схемы `<figcaption>` с содержательным комментарием, а не повтором подписи.
- Обязательный `role="img"` и `aria-label`.

## ОФОРМЛЕНИЕ

Файл начинается с `<!DOCTYPE html>`, `<html lang="ru">`, `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`. Весь CSS — одним блоком `<style>` в `<head>`, ровно этот:

```css
  :root{
    --paper:#f6f7f9; --ink:#19222e; --ink-soft:#55637a; --rule:#d5dbe4;
    --tag:#2f4b9b; --attr:#9a5b12; --value:#3d7a5a; --panel:#ffffff; --bad:#a33a3a;
  }
  *{box-sizing:border-box}
  html{-webkit-text-size-adjust:100%;scroll-behavior:smooth}
  body{margin:0;background:var(--paper);color:var(--ink);
    font-family:"Inter","Segoe UI",Roboto,Helvetica,Arial,sans-serif;font-size:16px;line-height:1.62}
  .wrap{max-width:44rem;margin:0 auto;padding:2rem 1.15rem 4rem}
  header.top{border-bottom:2px solid var(--ink);padding-bottom:1.1rem;margin-bottom:1.6rem}
  .kicker{font-size:.82rem;color:var(--ink-soft);margin:0 0 .35rem}
  h1{font-family:Georgia,"Times New Roman",serif;font-weight:400;font-size:1.9rem;line-height:1.15;margin:0 0 .5rem}
  .lead{margin:0;color:var(--ink-soft);font-size:.95rem}
  nav.toc{background:var(--panel);border:1px solid var(--rule);border-radius:2px;padding:.9rem 1rem;margin-bottom:2.4rem}
  nav.toc p{margin:0 0 .5rem;font-size:.8rem;color:var(--ink-soft)}
  nav.toc ol{margin:0;padding-left:1.4rem;font-size:.92rem}
  nav.toc li{margin:.22rem 0}
  nav.toc a{color:var(--tag);text-decoration:none}
  nav.toc a:hover,nav.toc a:focus{text-decoration:underline}
  section.q{padding-top:1.2rem;margin-top:2.6rem;border-top:1px solid var(--rule)}
  section.q:first-of-type{border-top:none}
  h2{font-family:Georgia,serif;font-weight:400;font-size:1.45rem;line-height:1.25;margin:0 0 1rem;padding-left:.75rem;border-left:3px solid var(--tag)}
  h2 .n{display:block;font-family:"Inter",sans-serif;font-size:.75rem;color:var(--ink-soft);margin-bottom:.2rem}
  h3{font-size:1.02rem;font-weight:600;margin:1.8rem 0 .5rem}
  h4{font-size:.95rem;font-weight:600;margin:1.2rem 0 .35rem;color:var(--ink-soft)}
  p{margin:.7rem 0}
  ul,ol.list{margin:.6rem 0;padding-left:1.2rem}
  li{margin:.34rem 0}
  code{font-family:"SF Mono",Consolas,"Liberation Mono",monospace;font-size:.88em;
    background:#e9edf3;padding:.1em .32em;border-radius:3px;color:var(--tag)}
  pre{background:var(--panel);border:1px solid var(--rule);border-left:3px solid var(--tag);
    padding:.85rem .9rem;overflow-x:auto;margin:.9rem 0;border-radius:2px}
  pre code{background:none;padding:0;color:var(--ink);font-size:.8rem;line-height:1.55}
  pre.bad{border-left-color:var(--bad)}
  pre.good{border-left-color:var(--value)}
  .cmt{color:var(--ink-soft)}
  table{width:100%;border-collapse:collapse;margin:1rem 0;font-size:.87rem}
  th,td{border-bottom:1px solid var(--rule);padding:.5rem .4rem;text-align:left;vertical-align:top}
  th{font-weight:600;color:var(--ink-soft);font-size:.79rem}
  .mono td:first-child{white-space:nowrap;font-family:"SF Mono",Consolas,monospace;color:var(--tag);font-size:.84rem}
  figure{margin:1.4rem 0;background:var(--panel);border:1px solid var(--rule);border-radius:2px;padding:.9rem .7rem .6rem}
  figure svg{display:block;width:100%;height:auto}
  figcaption{font-size:.79rem;color:var(--ink-soft);margin-top:.6rem;padding:0 .3rem;line-height:1.45}
  .note{background:#fdf6ec;border:1px solid #ecd9b8;border-radius:2px;padding:.75rem .9rem;margin:1.1rem 0;font-size:.93rem}
  .note b{color:#8a5410}
  .ask{background:#eef2fb;border:1px solid #c9d4ee;border-radius:2px;padding:.75rem .9rem;margin:1.4rem 0;font-size:.93rem}
  .ask b{color:var(--tag)}
  .ask ul{margin:.4rem 0 0}
  .up{font-size:.8rem}
  .up a{color:var(--ink-soft);text-decoration:none}
  .s-box{fill:#fff;stroke:var(--rule);stroke-width:1.5}
  .s-box-tag{fill:#eef2fb;stroke:var(--tag);stroke-width:1.5}
  .s-box-alt{fill:#f2f8f4;stroke:var(--value);stroke-width:1.5}
  .s-box-warn{fill:#fdf6ec;stroke:var(--attr);stroke-width:1.5}
  .s-box-bad{fill:#fbeeee;stroke:var(--bad);stroke-width:1.5}
  .s-line{stroke:var(--ink-soft);stroke-width:1.2;fill:none}
  .s-lead{stroke:var(--attr);stroke-width:1;fill:none}
  .s-t{font-family:"SF Mono",Consolas,monospace;font-size:12px;fill:var(--ink)}
  .s-lbl{font-family:"Inter","Segoe UI",sans-serif;font-size:11.5px;fill:var(--ink-soft)}
  .s-lbl-a{font-family:"Inter",sans-serif;font-size:11.5px;fill:var(--attr)}
  .s-head{font-family:"Inter",sans-serif;font-size:12.5px;font-weight:600;fill:var(--ink)}
  .s-tag{fill:var(--tag)} .s-attr{fill:var(--attr)} .s-val{fill:var(--value)}
  footer{margin-top:3rem;padding-top:1rem;border-top:1px solid var(--rule);font-size:.85rem;color:var(--ink-soft)}
  @media (max-width:420px){body{font-size:15px}h1{font-size:1.55rem}h2{font-size:1.25rem}.wrap{padding:1.4rem .9rem 3rem}}
  @media print{body{background:#fff}figure,pre{break-inside:avoid}h2{break-after:avoid}nav.toc{display:none}}
```

Весь контент — внутри `<div class="wrap">`. Никакого JavaScript, никаких внешних шрифтов и скриптов.

## ТЕХНИЧЕСКИЕ ЛОВУШКИ

- Внутри `<pre>` и `<code>` экранируй `<`, `>`, `&` как `&lt;`, `&gt;`, `&amp;`. Особенно в примерах разметки и в сигнатурах с `->`.
- В heredoc используй `<< 'EOF'` с кавычками, иначе bash подставит `$`-переменные из кода.
- Уникальные id у `<marker>` в каждом SVG.

## ПОСЛЕ ФАЙЛА

В чате, не в документе, напиши коротко:

1. Где требования PDF расходятся с общепринятой практикой и что с этим делать на защите.
2. Какие допущения ты сделал (стек, вариант, трактовка неоднозначных формулировок).
3. Слабые места методички: какие темы раскрыты поверхностно, что намеренно не включено и почему.

Без похвалы в мой адрес и без пересказа содержания документа.
