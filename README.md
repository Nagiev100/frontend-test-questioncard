# frontend-test-questioncard

## Часть 1. Архитектура компонента

```
QuestionCard (container)
├── QuestionStem
│     └── TipTapRenderer
│           └── KaTeXRenderer (error boundary)
├── AnswerOptions
│     └── AnswerOption (radio / button)
├── ActionBar
│     └── CheckButton
├── Explanation
│     └── TipTapRenderer
├── DemoOverlay (optional)
```

- где хранится selectedAnswer
  
  selectedAnswerId - ID выбранного ответа, хранится в конейнере QuestionCard (единый источник истины) 

- где хранится isChecked

  Показатель того, что ответ выбран, хранится в конейнере QuestionCard (влияет на весь UI)

- что сбрасывается при смене questionId

  Полностью брасывается состояние компонента

- что будет, если пользователь кликает очень быстро\

  Нужно добавить флаг isChecking - показывает, что ответ проверяется, аналогично isChecked хранится в в конейнере QuestionCard


## Часть 2. Псевдокод логики

```
state:
  selectedAnswerId = null
  isChecked = false
  isChecking = false
  checkResult = null

onSelectAnswer(answerId):
  if isChecked:
    return   // нельзя менять после check
  selectedAnswerId = answerId

checkButtonDisabled =
  !selectedAnswerId || isChecked || isChecking

onCheckAnswer():
  if checkButtonDisabled:
    return

  isChecking = true

  try:
    result = api.checkAnswer(questionId, selectedAnswerId)
    checkResult = result
    isChecked = true
  catch error:
    showToast("Ошибка проверки. Попробуйте ещё раз")
  finally:
    isChecking = false

showExplanation =
  isChecked && explanationExists && !isDemo

onQuestionIdChange():
  resetState()

resetState():
  selectedAnswerId = null
  isChecked = false
  isChecking = false
  checkResult = null
```

## Часть 3. Edge cases и UX

- explanation отсутствует

  Показываем заглушку "Объяснение к этому вопросу недоступно" или т.п.

- в stem только формулы

  Центрирование контента, KaTeX рендерится блочно, Скролл, если формула длинная, как-то так:
  ```
    - Answer 1
    -   x² + 1/x
    - Answer 3
  ``` 

- в stem очень длинный текст
  
  Если длинные формулы добавляем скролл, обычный текст переносим

- KaTeX упал с ошибкой

  ErrorBoundary - "[! Формула не может быть отображена]" или т.п.

- пользователь меняет ответ после check

  Ответы задизейблемы, после выбора (isChecked === true)

- пользователь в demo режиме

  explanation - блюрим
  Отображаем текст - "Объяснение доступно только в полной версии"
  СТА - "Открыть полный доступ"