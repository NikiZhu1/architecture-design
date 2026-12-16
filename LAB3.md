# Лабораторная работа №3. Принципы проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| **Учащийся** | Жуланов Никита Сергеевич |
| **Группа** | РИС-23-2 |
| **Вариант** | Todoshi - Система автоматизированного планирования и распределения задач |
| **Ссылка на работу №1** | [ссылка](https://github.com/NikiZhu1/architecture-design/blob/main/README.md) |
| **Ссылка на работу №2** | [ссылка](https://github.com/NikiZhu1/architecture-design/blob/main/LAB2.md) |
| **Хранилище** | База данных PostgreSQL  |
| **Выбранный вариант использования** | Автоматическое планирование задач |

**Тема:** Использование принципов проектирования на уровне методов и классов.

**Цель:** Получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

---

## Краткое описание выбранного варианта использования

Выбран вариант использования «Автоматическое планирование задач». Показано взаимодействие веб-приложения с серверными компонентами при формировании расписания с учётом задач, временных ограничений, существующих расписаний и событий из внешнего календаря.

---

## Оглавление

1. [Диаграмма контейнеров](#1-диаграмма-контейнеров)
2. [Диаграмма компонентов](#2-диаграмма-компонентов)
3. [Диаграмма последовательностей](#3-диаграмма-последовательности)
4. [Модель базы данных](#4-модель-базы-данных)
5. [Применение основных принципов разработки](#5-применение-основных-принципов-разработки)
6. [Дополнительные принципы разработки](#6-дополнительные-принципы-разработки)

---

## 1. Диаграмма контейнеров

Детализируемый контейнер: **Сервер приложения**

<img width="1765" height="782" alt="image" src="https://github.com/user-attachments/assets/8148f218-2e43-4022-a4df-a59d95556656" />

---

## 2. Диаграмма компонентов

Детализируемые компоненты: **PlanningController**, **SchedulingService**, **CalendarAdapter**, **TaskRepository**, **ScheduleRepository**.

<img width="1743" height="1039" alt="image" src="https://github.com/user-attachments/assets/fcb574a5-1abb-4f81-a3cd-ac6b33fade57" />

| № | Компонент | Роль | Функциональное требование | Файл с кодом |
|---|---|---|---|---|
| [1] | PlanningController | Контроллер | FR-04, FR-05 | `src/server/controllers/planning.controller.ts` |
| [2] | SchedulingService | Служба / предметная логика | FR-04, FR-05 | `src/server/services/scheduling.service.ts` |
| [3] | CalendarAdapter | Интеграция | FR-09, FR-05 | `src/server/integrations/calendar.adapter.ts` |
| [4] | TaskRepository | Хранилище | FR-02, FR-03, FR-05 | `src/server/repositories/task.repository.ts` |
| [5] | ScheduleRepository | Хранилище | FR-04, FR-06 | `src/server/repositories/schedule.repository.ts` |

---

## 3. Диаграмма последовательности

На диаграмме представлен вариант использования «Автоматическое планирование задач». Показано взаимодействие веб-приложения с серверными компонентами при формировании расписания с учётом задач, временных ограничений, существующих расписаний и событий из внешнего календаря.

![Диаграмма последовательности](./sequence.png)

**Пояснения к сценарию:**

Пользователь запускает планирование через веб-приложение, после чего сервер получает необходимые данные из базы данных и загружает события внешнего календаря. SchedulingService выполняет алгоритм распределения задач с учётом приоритетов и доступных временных интервалов. В точке ветвления alt проверяется, удалось ли разместить все задачи: если да, расписание сохраняется в базе данных и возвращается клиенту с кодом 200 OK, если нет, клиент получает код 409 Conflict и список неразмещённых задач. Веб-приложение отображает полученный результат пользователю.

---

## 4. Модель базы данных

![Базы данных](./er.png)

**Пояснения:**

На ER-диаграмме представлены сущности Users, ToDos, TimePlans, ScheduledTasks, UserCalendars и TimeSlots, которые отвечают за хранение пользователей, задач, планов и расписания. Связи между ними разделяют исходные задачи, созданные пользователем, и задачи, уже распределённые по временным интервалам. Также хранятся настройки календаря и доступные периоды для планирования. Кратности связей определяются тем, что один пользователь может иметь несколько задач, календарей и планов, а один план может включать несколько запланированных задач.

---

## 5. Применение основных принципов разработки

В проекте нет классов с точными именами `PlanningController`, `SchedulingService`, `CalendarAdapter`, `TaskRepository`, `ScheduleRepository`. Их функциональные аналоги:

- `ToDoController` — контроллер планирования;
- `ToDoPlanningService` — сервис планирования;
- `UserCalendarService` — адаптация и обработка календарей;
- `ToDoRepository` — хранилище задач;
- `ScheduledTaskRepository` — хранилище запланированных сегментов.

### 5.1 KISS — «делай проще»

**Где:** `WebApplication1/Controllers/ToDoController.cs`.

```csharp
[HttpPost("plan")]
public async Task<IActionResult> PlanAsync(
    [FromBody] List<PlanningEventDto>? events,
    [FromQuery] string? timeZoneId = null)
{
    var authorizedUserId = GetAuthorizedUserId();
    if (authorizedUserId is null)
        return Unauthorized("Invalid token");

    var planningEvents = events?
        .Select(x => new PlanningCalendarEvent(
            x.Title,
            x.Start,
            x.End))
        .ToList();

    var result = await toDoPlanningService.PlanAsync(
        authorizedUserId.Value,
        timeZoneId,
        planningEvents);

    return Ok(result);
}
```

**Что даёт:** контроллер выполняет только проверку пользователя, преобразование DTO и вызов сервиса. Сложная логика планирования не смешивается с обработкой HTTP-запроса.

### 5.2 YAGNI — «не понадобится — не делай»

**Где:** `WebApplication1/BusinessLogic/Services/UserCalendarService.cs`.

```csharp
private static string NormalizeFormat(string format)
{
    if (string.IsNullOrWhiteSpace(format))
        throw new ArgumentException("Format is required.");

    var normalized = format.Trim().ToLowerInvariant();

    if (normalized != IcsFormat && normalized != GoogleFormat)
        throw new ArgumentException(
            "Format must be either 'ics' or 'google'.");

    return normalized;
}
```

**Что даёт:** сервис поддерживает только реально необходимые форматы календарей — `ics` и `google`. Код не содержит преждевременных адаптеров для форматов, которые пока не используются.

### 5.3 DRY — «не повторяйся»

**Где:** `WebApplication1/JsonConverters/FlexibleDateTimeJsonConverters.cs`.

```csharp
public sealed class FlexibleNullableDateTimeJsonConverter
    : JsonConverter<DateTime?>
{
    private readonly FlexibleDateTimeJsonConverter _inner = new();

    public override DateTime? Read(
        ref Utf8JsonReader reader,
        Type typeToConvert,
        JsonSerializerOptions options)
    {
        if (reader.TokenType == JsonTokenType.Null)
            return null;

        return _inner.Read(
            ref reader,
            typeof(DateTime),
            options);
    }

    public override void Write(
        Utf8JsonWriter writer,
        DateTime? value,
        JsonSerializerOptions options)
    {
        if (value is null)
        {
            writer.WriteNullValue();
            return;
        }

        _inner.Write(writer, value.Value, options);
    }
}
```

**Что даёт:** правила работы с датами написаны один раз и переиспользуются для обычных и nullable-дат. Если добавить новый формат даты, достаточно изменить только FlexibleDateTimeJsonConverter.

### 5.4 SRP — принцип единственной ответственности

**Где:** `WebApplication1/DataAccess/Repositories/ToDoRepository.cs`.

```csharp
internal class ToDoRepository(AppContext context)
    : IToDoRepository
{
    public async Task AddAsync(ToDo toDo)
    {
        await context.ToDos.AddAsync(toDo);
        await context.SaveChangesAsync();
    }

    public async Task<ToDo?> GetByIdAsync(int id)
    {
        return await context.ToDos
            .FirstOrDefaultAsync(x => x.Id == id);
    }

    public async Task<IEnumerable<ToDo>> GetByUserIdAsync(int userId)
    {
        return await context.ToDos
            .Where(x => x.UserId == userId)
            .ToListAsync();
    }
}
```

**Что даёт:** `ToDoRepository` отвечает только за сохранение и чтение задач. Бизнес-правила планирования и проверка прав пользователей находятся в других слоях.

### 5.5 OCP — принцип открытости/закрытости

**Где:** `WebApplication1/Controllers/ToDoController.cs` и `BusinessLogic/Services/Interfaces/IToDoPlanningService.cs`.

```csharp
public class ToDoController(
    IToDoService toDoService,
    ITimePlanService timePlanService,
    IToDoPlanningService toDoPlanningService)
    : ControllerBase
{
    [HttpPost("plan")]
    public async Task<IActionResult> PlanAsync(
        [FromBody] List<PlanningEventDto>? events,
        [FromQuery] string? timeZoneId = null)
    {
        var planningEvents = events?
            .Select(x => new PlanningCalendarEvent(
                x.Title,
                x.Start,
                x.End))
            .ToList();

        var result = await toDoPlanningService.PlanAsync(
            GetAuthorizedUserId()!.Value,
            timeZoneId,
            planningEvents);

        return Ok(result);
    }
}
```

```csharp
public interface IToDoPlanningService
{
    Task<ToDoPlanningResult> PlanAsync(
        int userId,
        string? timeZoneId,
        IReadOnlyCollection<PlanningCalendarEvent>? externalEvents = null,
        CancellationToken cancellationToken = default);
}
```

**Что даёт:** контроллер обращается к планировщику через интерфейс IToDoPlanningService и не знает, как именно строится расписание. Поэтому алгоритм планирования можно заменить новой реализацией, не переписывая контроллер.

### 5.6 LSP — принцип подстановки Барбары Лисков

**Где:** `DataAccess/Repositories/Interfaces/IScheduledTaskRepository.cs` и `DataAccess/Repositories/ScheduledTaskRepository.cs`.

```csharp
public interface IScheduledTaskRepository
{
    Task AddAsync(ScheduledTask scheduledTask);
    Task AddRangeAsync(IEnumerable<ScheduledTask> scheduledTasks);
    Task UpdateAsync(ScheduledTask scheduledTask);
    Task DeleteAsync(int id);
    Task DeleteByIdsAsync(IEnumerable<int> ids);
    Task<ScheduledTask?> GetByIdAsync(int id);
    Task<IEnumerable<ScheduledTask>> GetByTaskIdAsync(int taskId);
}
```

```csharp
internal class ScheduledTaskRepository(AppContext context)
    : IScheduledTaskRepository
{
    public async Task<ScheduledTask?> GetByIdAsync(int id)
    {
        return await context.ScheduledTasks
            .FirstOrDefaultAsync(x => x.Id == id);
    }

    public async Task<IEnumerable<ScheduledTask>> GetByTaskIdAsync(
        int taskId)
    {
        return await context.ScheduledTasks
            .Where(x => x.TaskId == taskId)
            .ToListAsync();
    }
}
```

**Что даёт:** `ScheduledTaskRepository` можно подставить вместо любой другой реализации `IScheduledTaskRepository`. Клиенты работают с контрактом репозитория и не зависят от конкретного способа хранения данных.

### 5.7 ISP — принцип разделения интерфейсов

**Где:** `BusinessLogic/Services/Interfaces/IToDoPlanningService.cs` и `ITimeSlotService.cs`.

```csharp
public interface IToDoPlanningService
{
    Task<ToDoPlanningResult> PlanAsync(
        int userId,
        string? timeZoneId,
        IReadOnlyCollection<PlanningCalendarEvent>? externalEvents = null,
        CancellationToken cancellationToken = default);
}
```

```csharp
public interface ITimeSlotService
{
    Task AddAsync(TimeSlot timeSlot);
    Task<bool> UpdateAsync(TimeSlot timeSlot);
    Task<bool> DeleteAsync(int id);
    Task<TimeSlot?> GetByIdAsync(int id);
    Task<IEnumerable<TimeSlot>> GetByTimePlanIdAsync(int timePlanId);
}
```

**Что даёт:** разные клиенты зависят только от узких интерфейсов своей области. Планировщику не требуется подключать методы работы со слотами, а потребителю временных слотов — методы планирования задач.

### 5.8 DIP — принцип инверсии зависимостей

**Где:** `WebApplication1/BusinessLogic/Services/ToDoPlanningService.cs`.

```csharp
internal sealed class ToDoPlanningService(
    IToDoRepository toDoRepository,
    ITimeSlotRepository timeSlotRepository,
    IScheduledTaskRepository scheduledTaskRepository)
    : IToDoPlanningService
{
    public async Task<ToDoPlanningResult> PlanAsync(
        int userId,
        string? timeZoneId,
        IReadOnlyCollection<PlanningCalendarEvent>? externalEvents = null,
        CancellationToken cancellationToken = default)
    {
        var allToDos =
            (await toDoRepository.GetByUserIdAsync(userId)).ToList();

        var existingScheduled =
            (await scheduledTaskRepository
                .GetByTaskIdsAsync(allToDos.Select(x => x.Id)))
            .ToList();

        // Алгоритм планирования...
    }
}
```

```csharp
serviceCollection.AddScoped<IToDoRepository, ToDoRepository>();
serviceCollection.AddScoped<ITimeSlotRepository, TimeSlotRepository>();
serviceCollection.AddScoped<IScheduledTaskRepository,
    ScheduledTaskRepository>();
```

**Что даёт:** бизнес-логика зависит от абстракций репозиториев, а не от Entity Framework Core или конкретной базы данных. Реализацию можно заменить, например на тестовую или работающую с другим хранилищем.

---

## 6. Дополнительные принципы разработки

### **6.1 BDUF — масштабное проектирование прежде всего**

**Что это:** Подход, при котором основная часть архитектуры и требований определяется до начала разработки. Предполагается, что заранее продуманная структура позволит избежать серьёзных изменений в дальнейшем.

**Применимость в проекте:** Для системы автоматизированного планирования задач необходимо заранее определить основные компоненты, их взаимодействие, структуру базы данных и принцип работы алгоритма распределения задач. Однако некоторые решения, например правила выбора временных интервалов, могут потребовать корректировки в процессе разработки и тестирования.

**Заключение:** отклоняем, потому что полное проектирование системы до начала разработки может привести к лишним затратам времени. Достаточно заранее определить общую архитектуру и основные требования, оставив возможность изменять отдельные решения.

### **6.2 SoC — разделение ответственности**

**Что это:** Принцип разделения программы на отдельные части, каждая из которых отвечает за определённую задачу. Это упрощает разработку, тестирование и дальнейшее сопровождение системы.

**Применимость в проекте:** В системе этот принцип реализуется через разделение клиентской и серверной частей, а также компонентов сервера. Например, `PlanningController` обрабатывает запросы, `SchedulingService` выполняет алгоритм распределения задач, а `TaskRepository` и `ScheduleRepository` отвечают за работу с данными.

**Заключение:** применяем, потому что разделение ответственности позволяет независимо изменять алгоритм планирования, пользовательский интерфейс и механизмы хранения данных, не затрагивая остальные части системы.

### **6.3 MVP — минимально жизнеспособный продукт**

**Что это:** Подход, при котором сначала разрабатывается минимальная версия продукта с основными функциями, достаточными для решения главной задачи. Остальные возможности добавляются после проверки работоспособности базовой версии.

**Применимость в проекте:** В первую версию системы можно включить создание задач, настройку временных интервалов, автоматическое распределение задач и просмотр расписания. Подключение внешних календарей и дополнительные возможности управления задачами можно реализовать позднее.

**Заключение:** применяем, потому что MVP позволит сначала проверить работу основного алгоритма планирования и получить работоспособную систему, не тратя время на реализацию всех дополнительных функций.

### **6.4 PoC — доказательство концепции**

**Что это:** Подход, при котором создаётся экспериментальная реализация для проверки технической возможности и работоспособности определённой идеи. Такой прототип не обязательно должен обладать полноценным интерфейсом или быть готовым к использованию.

**Применимость в проекте:** PoC можно использовать для проверки алгоритма автоматического распределения задач. Например, реализовать небольшой прототип, который получает несколько задач с разными приоритетами, длительностью и дедлайнами, а затем пытается разместить их в доступных временных интервалах.

**Заключение:** применяем, потому что предварительная проверка алгоритма позволит выявить проблемы с распределением задач и обработкой временных ограничений до его интеграции в основную систему.
