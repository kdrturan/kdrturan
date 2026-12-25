# Abdulkadir Turan

Backend developer building financial systems in .NET. Computer engineering graduate of Üsküdar University, and a student of 42 School, where I learned C from memory up. Looking for a backend role in fintech.

## Featured

### [Banking](https://github.com/kdrturan/Fintech)

A digital banking backend in .NET 10, built around what makes moving money hard: a double-entry ledger, concurrent transfers, retries and crashes, and messages that must not be lost.

- Transfers lock accounts in order, replay the first response to a retried `Idempotency-Key`, and are finished by a recovery job after a crash.
- Every change is announced through a transactional outbox and RabbitMQ to idempotent consumers; a hash-chained audit log records who did what.
- A modular monolith whose Notifications module was later moved into a service of its own, behind a gateway, without losing a message.
- Health checks, logs, traces and metrics through OpenTelemetry, alarms tested like code, nightly ledger reconciliation.
- **772 tests** on real PostgreSQL and RabbitMQ through Testcontainers, and **47 ADRs** that say why.

`C#` `ASP.NET Core` `EF Core` `PostgreSQL` `RabbitMQ` `Valkey` `OpenTelemetry` `Docker` `xUnit`

### [ISO 8583](https://github.com/kdrturan/iso-8583)

The message format behind card payments, written from scratch: a codec for the MTI, bitmaps and fields, and a TCP echo server and client with length-prefixed frames. Then compared with NetCore8583: the same bytes, and a much stricter reader.

- Every broken input is refused with the byte it breaks at; the PAN is masked wherever a message is printed.
- **255 tests**, including split and stuck-together TCP frames, and **8 ADRs**.

`C#` `.NET 10` `TCP` `xUnit`

## Other projects

| Project | What it is |
|---|---|
| [eShop Microservices](https://github.com/kdrturan/eshop-microservises) | An e-commerce system in .NET 8 microservices: CQRS, DDD, vertical slices, gRPC, RabbitMQ with MassTransit, Redis, a YARP gateway |
| [Credit risk prediction](https://github.com/kdrturan/makine-ogrenmesi-final-odev) | An end-to-end machine learning project that predicts whether a loan application is risky: five models compared, and explained (Python, scikit-learn) |
| [Robot Mobile App](https://github.com/kdrturan/Robot-Mobile-App) | A React Native app that controls a ROS robot over Wi-Fi |
| [Blucky](https://github.com/kdrturan/Blucky) | A link page stored on the Sui blockchain, with Walrus storage |
| [Minishell](https://github.com/kdrturan/Minishell) | A POSIX shell in C: parsing, pipes, redirections, signals |
| [Philosophers](https://github.com/kdrturan/Ft_Philosophers) | The dining philosophers with POSIX threads and mutexes, in C |

## Tools

![Tools](https://skillicons.dev/icons?i=cs,dotnet,postgres,rabbitmq,redis,docker,aws,jenkins,githubactions,linux,git,c,python,ts,angular,react,java,spring&perline=9)
