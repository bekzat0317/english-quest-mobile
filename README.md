# English Quest — ағылшын тілін ойын арқылы үйрену мобильді қосымшасы

English Quest — ағылшын тілін ойын форматында үйренуге арналған мобильді қосымша. Пайдаланушы тақырыптық тапсырмаларды орындайды, жауаптарына кері байланыс алады және жинаған ұпайын бақылайды. Қосымша ағылшын тілін өз бетінше үйренетін оқушылар мен студенттерге арналған.

## Мақсаты
Ағылшын тілін интерактивті тапсырмалар мен ойын элементтері арқылы меңгеруді жеңілдету.

## Пайдаланушылар
- Оқушы немесе студент
- Контент әкімшісі

## Талаптар
1. Пайдаланушы тіркеліп, жүйеге кіре алады.
2. Пайдаланушы ағылшын тілі тапсырмаларының тақырыбын таңдайды.
3. Жүйе таңдалған тақырып бойынша сұрақтарды көрсетеді.
4. Пайдаланушы сұраққа жауап беріп, оны жібереді.
5. Жүйе жауаптың дұрыстығын тексеріп, нәтижесін көрсетеді.
6. Жүйе дұрыс жауап үшін ұпай есептейді.
7. Жүйе тапсырма нәтижесін деректер базасына сақтайды.
8. Пайдаланушы жеке прогресін көре алады.

## Құжаттама
- [Activity: тапсырмаға жауап беру](docs/analysis/activity-answer-quiz.png)
- [Sequence: тапсырмаға жауап беру](docs/analysis/sequence-answer-quiz.png)

Диаграммалардың өңделетін нұсқалары `docs/analysis/` папкасында `.drawio` форматында сақталған.

## 13-апта. Деректер ағындары және деректер қорын жобалау

### DFD диаграммалары

- [DFD Context](docs/analysis/dfd-context.png)
- [DFD Level 0](docs/analysis/dfd-level0.png)
- [DFD Level 1](docs/analysis/dfd-level1.png)

### Деректер қоры

- [ERD диаграммасы](docs/database/erd.png)
- [PostgreSQL коды](docs/database/schema.sql)
- [SQL нәтижелері](docs/database/query-results.png)

Деректер қоры PostgreSQL 17 жүйесінде жасалды.
6 кесте құрылып, 25 тестілік жазба енгізілді.
JOIN және GROUP BY сұраныстары сәтті орындалды.

### Қорытынды

English Quest мобильді қосымшасының деректер
ағындары модельденіп, деректер қоры жобаланды.
Кестелер арасындағы байланыстар анықталып,
SQL сұраныстары тәжірибе жүзінде тексерілді.



## 14-апта. Интерфейс

[Навигация диаграммасы](docs/ui/navigation.png) · [Draw.io](docs/ui/navigation.drawio)

| Экран | Талап | Кесте және бағандар |
|---|---|---|
| [Кіру](docs/ui/screens/01-login.png) | Т1 | users.email |
| [Басты бет](docs/ui/screens/02-home.png) | Т2 | users.name |
| [Тақырыптар](docs/ui/screens/03-topics.png) | Т2, Т3 | topics.id, title |
| [Сұрақ](docs/ui/screens/04-quiz.png) | Т3, Т4 | questions.question_text, answers.id, answer_text; attempts.user_id, answer_id |
| [Нәтиже](docs/ui/screens/05-result.png) | Т5–Т7 | answers.is_correct, attempts.score, attempted_at |
| [Прогресс](docs/ui/screens/06-progress.png) | Т8 | users.name, attempts.user_id, score (SUM) |
| [Тіркелу](docs/ui/screens/07-register.png) | Т1 | users.name, email, role |

ID мәндері жүйеде беріледі; attempted_at әдепкі CURRENT_TIMESTAMP; role әдепкі интерфейс таңдауы student. Пароль бағаны жоқ, сондықтан кіру тек прототип, нақты аутентификация емес.

| Түс | Мағынасы |
|---|---|
| #F4F6FA | Фон |
| #18243B | Мәтін |
| #315ACB | Әрекет |
| #16834B | is_correct=true, score=10 |
| #B42318 | is_correct=false, score=0, валидация |

Schema-да status бағаны жоқ; жауап күйі is_correct және score арқылы көрсетіледі.

[Интерфейсті бағалау](docs/ui/evaluation.md)

- [Дұрыс жауап нәтижесі](docs/ui/screens/05-result-correct.png)
