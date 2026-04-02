# Диаграммы системы контекстуального перевода разговорной речи

Этот файл собирает все UML-диаграммы проекта в одном месте: исходный код, визуальный результат и краткое пояснение по каждой диаграмме.

## 1. Диаграмма вариантов использования

### Визуальный результат

![Диаграмма вариантов использования](./user.svg)

### Код диаграммы

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Пользователь" as User
actor "Сервис STT\n(распознавание речи)" as STT
actor "Сервис базового\nмашинного перевода" as MT

rectangle "Система контекстуального перевода разговорной речи" {

  usecase "Загрузить аудиофайл\nили видеофайл" as UC1
  usecase "Запустить обработку\nречи" as UC2
  usecase "Получить расшифровку\nдиалога" as UC3
  usecase "Сформировать\nконтекстуальный перевод" as UC4
  usecase "Извлечь контекстные\nпризнаки" as UC5
  usecase "Определить регистр\nи разговорную лексику" as UC6
  usecase "Выполнить базовый\nперевод" as UC7
  usecase "Сгенерировать 3 наиболее\nрелевантных варианта перевода" as UC8
  usecase "Оценить уверенность\nперевода" as UC9
  usecase "Просмотреть итоговый\nперевод" as UC10
  usecase "Просмотреть альтернативные\nварианты перевода" as UC11
  usecase "Просмотреть синхронные\nсубтитры" as UC12
  usecase "Просмотреть цветовую\nиндикацию уверенности" as UC13
  usecase "Сохранить результат" as UC14
}

User --> UC1
User --> UC2
User --> UC10
User --> UC11
User --> UC12
User --> UC13
User --> UC14

STT --> UC3
MT --> UC7

UC2 .> UC3 : <<include>>
UC2 .> UC4 : <<include>>

UC4 .> UC5 : <<include>>
UC4 .> UC6 : <<include>>
UC4 .> UC7 : <<include>>
UC4 .> UC8 : <<include>>
UC4 .> UC9 : <<include>>

UC11 .> UC10 : <<extend>>
UC12 .> UC10 : <<extend>>
UC13 .> UC10 : <<extend>>

@enduml
```

### Комментарий

Эта диаграмма показывает систему с точки зрения пользователя и внешних сервисов. Пользователь загружает файл, запускает обработку, просматривает перевод, альтернативные варианты, субтитры и оценки уверенности, а внешние сервисы STT и машинного перевода участвуют в распознавании речи и построении базового перевода.

## 2. Диаграмма активности

### Визуальный результат

![Диаграмма активности](./activity.svg)

### Код диаграммы

```plantuml
@startuml
start

:Загрузка аудио/видеофайла;
:Проверка формата и доступности файла;

if (Файл корректен?) then (Да)
  :Передача файла в модуль STT;
  :Распознавание речи;
  
  if (Речь распознана?) then (Да)
    :Формирование расшифровки диалога;
    :Сегментация на реплики;
    
    :Извлечение контекстных признаков;
    :Определение регистра речи;
    :Выявление разговорной,\nсленговой и сниженной лексики;
    :Анализ диалогического и\nтематического контекста;
    
    :Выполнение базового машинного перевода;
    :Генерация альтернативных\nвариантов перевода;
    :Ранжирование вариантов перевода;
    :Выбор 3 наиболее релевантных вариантов;
    
    :Оценка уверенности перевода;
    :Присвоение цветовой метки\n(зеленый / оранжевый / красный);
    
    :Формирование синхронных субтитров;
    :Формирование итогового результата;
    
    if (Пользователь хочет сохранить результат?) then (Да)
      :Сохранение перевода,\nсубтитров и оценок уверенности;
    else (Нет)
    endif
    
    :Отображение результата пользователю;
    stop
    
  else (Нет)
    :Фиксация ошибки распознавания речи;
    :Вывод сообщения об ошибке;
    stop
  endif

else (Нет)
  :Фиксация ошибки загрузки файла;
  :Вывод сообщения об ошибке;
  stop
endif

@enduml
```

### Комментарий

Эта диаграмма описывает пошаговый сценарий обработки медиафайла. В ней виден основной успешный путь: загрузка файла, распознавание речи, анализ контекста, перевод, оценка уверенности, создание субтитров и выдача результата, а также две ветки ошибок: некорректный файл и неудачное распознавание речи.

## 3. Диаграмма последовательности

### Визуальный результат

![Диаграмма последовательности](./sequence.svg)

### Код диаграммы

```plantuml
@startuml
actor "Пользователь" as User

participant "ContextualTranslationSystem" as CTS
participant "SpeechRecognizer" as STT
participant "ContextExtractor" as CE
participant "RegisterClassifier" as RC
participant "SlangDictionary" as SD
participant "BaseTranslator" as BT
participant "TranslationCandidateGenerator" as TCG
participant "ConfidenceEstimator" as Conf
participant "SubtitleGenerator" as SG

User -> CTS: загрузитьМедиафайл(mediaInput)
activate CTS

User -> CTS: запуститьОбработку()

CTS -> STT: recognize(mediaInput)
activate STT
STT --> CTS: transcript
deactivate STT

CTS -> CE: extractContext(transcript)
activate CE

CE -> RC: detectRegister(transcript.text)
activate RC
RC --> CE: registerType
deactivate RC

CE --> CTS: contextProfile
deactivate CE

CTS -> BT: translate(transcript.fullText)
activate BT
BT --> CTS: baseTranslation
deactivate BT

CTS -> TCG: generateCandidates(transcript,\ncontextProfile,\nbaseTranslation)
activate TCG

TCG -> SD: getPossibleTranslations(expressions)
activate SD
SD --> TCG: slangAlternatives
deactivate SD

TCG --> CTS: candidateList
deactivate TCG

loop для каждого кандидата
  CTS -> Conf: estimate(candidate, contextProfile)
  activate Conf
  Conf --> CTS: confidenceScore
  deactivate Conf
end

CTS -> SG: generateSubtitles(candidateList,\nconfidenceScores)
activate SG
SG --> CTS: subtitleLines
deactivate SG

CTS --> User: TranslationResult\n(итоговый перевод,\n3 варианта,\nоценки уверенности,\nсубтитры)
deactivate CTS
@enduml
```

### Комментарий

Эта диаграмма показывает, как именно взаимодействуют модули системы во времени. Сначала центральный компонент получает запрос от пользователя, затем последовательно обращается к распознаванию речи, извлечению контекста, базовому переводу, генерации кандидатов, оценке уверенности и генерации субтитров, после чего возвращает итоговый результат.

## 4. Диаграмма состояний

### Визуальный результат

![Диаграмма состояний](./state.svg)

### Код диаграммы

```plantuml
@startuml
[*] --> Idle

state "Ожидание входных данных" as Idle
state "Файл загружен" as Uploaded
state "Подготовка к обработке" as Preparing
state "Распознавание речи" as RecognizingSpeech
state "Текст расшифрован" as Transcribed
state "Извлечение контекстных признаков" as ExtractingContext
state "Контекст определен" as ContextReady
state "Базовый перевод выполнен" as BaseTranslated
state "Генерация вариантов перевода" as GeneratingCandidates
state "Оценка уверенности" as EstimatingConfidence
state "Формирование субтитров" as GeneratingSubtitles
state "Результат готов" as Completed
state "Ошибка обработки" as Error
state "Результат сохранен" as Saved

Idle --> Uploaded : загрузить файл
Uploaded --> Preparing : запустить обработку

Preparing --> RecognizingSpeech : файл валиден
Preparing --> Error : файл поврежден / формат не поддерживается

RecognizingSpeech --> Transcribed : речь успешно распознана
RecognizingSpeech --> Error : ошибка STT

Transcribed --> ExtractingContext : передать текст в модуль контекста
ExtractingContext --> ContextReady : признаки извлечены
ExtractingContext --> Error : контекст не определен

ContextReady --> BaseTranslated : выполнить базовый перевод
BaseTranslated --> GeneratingCandidates : передать в модуль генерации

GeneratingCandidates --> EstimatingConfidence : кандидаты сформированы
GeneratingCandidates --> Error : кандидаты не сформированы

EstimatingConfidence --> GeneratingSubtitles : оценки получены
EstimatingConfidence --> Error : ошибка расчета уверенности

GeneratingSubtitles --> Completed : субтитры и перевод готовы
GeneratingSubtitles --> Error : ошибка генерации субтитров

Completed --> Saved : сохранить результат
Completed --> Uploaded : загрузить новый файл

Saved --> Uploaded : загрузить новый файл
Saved --> [*]

Error --> Uploaded : повторить с новым файлом
Error --> [*]
@enduml
```

### Комментарий

Эта диаграмма отражает жизненный цикл системы во время обработки одного файла. Она показывает, в каких состояниях находится система, какие события переводят её дальше по конвейеру и на каких этапах возможен переход в состояние ошибки или завершения.

## 5. Диаграмма классов

### Визуальный результат

![Диаграмма классов](./classes.svg)

### Код диаграммы

```plantuml
@startuml
skinparam classAttributeIconSize 0

class ContextualTranslationSystem {
  - speechRecognizer: SpeechRecognizer
  - contextExtractor: ContextExtractor
  - registerClassifier: RegisterClassifier
  - slangDictionary: SlangDictionary
  - baseTranslator: BaseTranslator
  - candidateGenerator: TranslationCandidateGenerator
  - confidenceEstimator: ConfidenceEstimator
  - subtitleGenerator: SubtitleGenerator
  + processMedia(input: MediaInput): TranslationResult
}

class MediaInput {
  + fileName: String
  + filePath: String
  + format: String
  + duration: float
}

class Transcript {
  + fullText: String
  + language: String
  + utterances: List<Utterance>
}

class Utterance {
  + speakerId: String
  + startTime: float
  + endTime: float
  + text: String
  + emotionLabel: String
}

class SpeechRecognizer {
  + recognize(input: MediaInput): Transcript
}

class ContextProfile {
  + lexicalContext: String
  + dialogContext: String
  + registerType: String
  + topic: String
  + emotionalTone: String
  + confidence: float
}

class ContextExtractor {
  + extractContext(transcript: Transcript): ContextProfile
}

class RegisterClassifier {
  + detectRegister(text: String): String
  + detectStyle(text: String): String
}

class SlangDictionary {
  + findExpression(expr: String): String
  + getPossibleTranslations(expr: String): List<String>
}

class BaseTranslation {
  + sourceText: String
  + translatedText: String
}

class BaseTranslator {
  + translate(text: String): BaseTranslation
}

class TranslationCandidate {
  + text: String
  + registerLabel: String
  + score: float
}

class TranslationCandidateGenerator {
  + generateCandidates(
      transcript: Transcript,
      context: ContextProfile,
      baseTranslation: BaseTranslation
    ): List<TranslationCandidate>
}

class ConfidenceScore {
  + value: float
  + level: String
  + color: String
}

class ConfidenceEstimator {
  + estimate(
      candidate: TranslationCandidate,
      context: ContextProfile
    ): ConfidenceScore
}

class SubtitleLine {
  + startTime: float
  + endTime: float
  + text: String
  + color: String
}

class SubtitleGenerator {
  + generateSubtitles(
      candidates: List<TranslationCandidate>,
      scores: List<ConfidenceScore>
    ): List<SubtitleLine>
}

class TranslationResult {
  + finalTranslation: String
  + alternatives: List<TranslationCandidate>
  + subtitles: List<SubtitleLine>
  + confidenceScores: List<ConfidenceScore>
}

ContextualTranslationSystem *-- SpeechRecognizer
ContextualTranslationSystem *-- ContextExtractor
ContextualTranslationSystem *-- RegisterClassifier
ContextualTranslationSystem *-- SlangDictionary
ContextualTranslationSystem *-- BaseTranslator
ContextualTranslationSystem *-- TranslationCandidateGenerator
ContextualTranslationSystem *-- ConfidenceEstimator
ContextualTranslationSystem *-- SubtitleGenerator

SpeechRecognizer --> MediaInput
SpeechRecognizer --> Transcript

Transcript *-- "1..*" Utterance

ContextExtractor --> Transcript
ContextExtractor --> ContextProfile

RegisterClassifier --> Transcript
SlangDictionary --> TranslationCandidateGenerator

BaseTranslator --> BaseTranslation
BaseTranslator --> Transcript

TranslationCandidateGenerator --> Transcript
TranslationCandidateGenerator --> ContextProfile
TranslationCandidateGenerator --> BaseTranslation
TranslationCandidateGenerator --> "1..*" TranslationCandidate

ConfidenceEstimator --> TranslationCandidate
ConfidenceEstimator --> ContextProfile
ConfidenceEstimator --> ConfidenceScore

SubtitleGenerator --> TranslationCandidate
SubtitleGenerator --> ConfidenceScore
SubtitleGenerator --> "1..*" SubtitleLine

ContextualTranslationSystem --> TranslationResult
TranslationResult *-- "1..*" TranslationCandidate
TranslationResult *-- "1..*" ConfidenceScore
TranslationResult *-- "1..*" SubtitleLine
@enduml
```

### Комментарий

Эта диаграмма описывает статическую структуру системы. В ней видно, из каких сущностей и сервисов состоит решение, какие данные передаются между модулями и как центральный класс `ContextualTranslationSystem` объединяет распознавание речи, извлечение контекста, перевод, оценку качества и генерацию субтитров.
