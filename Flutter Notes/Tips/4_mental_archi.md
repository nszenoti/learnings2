
core/         -> interfaces, models, exceptions, usecases
infra/        -> http client, storage, platform bridges
services/     -> AuthService, ConfigService (uses infra)
features/     -> auth/home/blocs/repos/widgets
shared/       -> UI widgets, helpers


Core: What (Contract)
Infra: How  (Implementation)