# API List

This file contains a list of all API endpoints found in the codebase, organized by the file they appear in. `API_URL` typically refers to `import.meta.env.VITE_API_BASE_URL` or `${import.meta.env.VITE_API_BASE_URL}/api`.

## `app/utils/api.ts`
- `POST ${import.meta.env.VITE_API_BASE_URL}/auth/refresh`

## `app/routes/login.tsx`
- `POST /login` (relative to base URL defined in `app/utils/api.ts`)

## `app/routes/trainee/join.tsx`
- `POST ${API_URL}/sessions/${id}/scan`

## `app/routes/trainee/test.tsx`
- `GET ${API_URL}/sessions/${id}/trainee-attempts`
- `GET ${API_URL}/sessions/${id}/questions`
- `POST ${API_URL}/sessions/${id}/test/attempt`

## `app/routes/hr/create-session.tsx`
- `GET ${API_URL}/trainings`
- `GET ${API_URL}/users`
- `POST ${API_URL}/sessions`
- `https://api.qrserver.com/v1/create-qr-code/` (External)

## `app/routes/hr/profile.tsx`
- `GET ${API_URL}/users/${id}`
- `PUT ${API_URL}/users/${id}`

## `app/routes/hr/trainings.tsx`
- `GET ${API_URL}/trainings`

## `app/routes/hr/create-training.tsx`
- `POST ${API_URL}/trainings`
- `POST ${API_URL}/trainings/${trainingId}/questions`

## `app/routes/hr/dashboard.tsx`
- `GET ${API_URL}/users`
- `GET ${API_URL}/sessions`

## `app/routes/hr/sessions.tsx`
- `GET ${API_URL}/sessions`

## `app/routes/hr/users.tsx`
- `GET ${API_URL}/users`
- `PATCH ${API_URL}/users/${id}/status`
- `DELETE ${API_URL}/users/${id}`

## `app/routes/hr/view-training.tsx`
- `GET ${API_URL}/trainings/${id}`
- `GET ${API_URL}/questionsets/${fetchedTraining.currentQuestionSet._id}`

## `app/routes/hr/reports.tsx`
- `GET ${API_URL}/reports/attempts`

## `app/routes/home.tsx`
- `POST ${import.meta.env.VITE_API_BASE_URL}/sessions/${id}/validate`
- `GET ${import.meta.env.VITE_API_BASE_URL}/sessions/${id}/questions`

## `app/routes/me.tsx`
- `GET ${API_URL}/profile/stats`
- `PUT ${API_URL}/me/edit`

## `app/routes/facilitator/dashboard.tsx`
- `GET ${API_URL}/sessions`

## `app/routes/facilitator/sessiondetails.tsx`
- `GET ${API_URL}/sessions/${id}`
- `POST ${API_URL}/sessions/${session.id}/start`
- `POST ${API_URL}/sessions/${session.id}/end`
- `GET ${API_URL}/sessions/${session.id}/attempts`

## `app/routes/hse/trainings.tsx`
- `GET ${API_URL}/trainings`
- `DELETE ${API_URL}/trainings/${id}`

## `app/routes/hse/trainingdetails.tsx`
- `GET ${API_URL}/trainings/${id}`
- `GET ${API_URL}/questionsets/${fetchedTraining.currentQuestionSet._id}`
- `PUT ${API_URL}/trainings/${id}`
- `POST ${API_URL}/trainings/${id}/questions`

## `app/routes/hse/dashboard.tsx`
- `GET ${API_URL}/trainings`
- `DELETE ${API_URL}/trainings/${id}`

## `app/routes/admin/profile.tsx`
- `GET ${API_URL}/users/${id}`
- `PUT ${API_URL}/users/${id}`

## `app/routes/admin/trainings.tsx`
- `GET ${API_URL}/trainings`
- `DELETE ${API_URL}/trainings/${id}`

## `app/routes/admin/dashboard.tsx`
- `GET ${API_URL}/users`
- `GET ${API_URL}/trainings`
- `GET ${API_URL}/reports/attempts`

## `app/routes/admin/sessions.tsx`
- `GET ${API_URL}/sessions`

## `app/routes/admin/users.tsx`
- `GET ${API_URL}/users`
- `PATCH ${API_URL}/users/${id}/status`
- `DELETE ${API_URL}/users/${id}`

## `app/routes/admin/adduser.tsx`
- `POST ${import.meta.env.VITE_API_BASE_URL}/user-add`

## `app/routes/admin/reports.tsx`
- `GET ${API_URL}/reports/attempts`

## `app/routes/sessiondetails.tsx`
- `GET ${API_URL}/sessions/${id}`
- `POST ${API_URL}/sessions/${session.id}/start`
- `POST ${API_URL}/sessions/${session.id}/end`
- `GET ${API_URL}/sessions/${session.id}/attempts`

## `app/routes/view-training.tsx`
- `GET ${API_URL}/trainings/${id}`
- `GET ${API_URL}/questionsets/${fetchedTraining.currentQuestionSet._id}`
- `PUT ${API_URL}/trainings/${id}`
- `POST ${API_URL}/trainings/${id}/questions`

## `app/routes/hr/adduser.tsx`
- `POST ${API_URL}/user-add`
