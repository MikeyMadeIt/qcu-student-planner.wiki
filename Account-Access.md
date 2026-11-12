# Account Access

QCU Student Planner uses Google authentication and administrator-managed approval to control access to the application.

## Authentication method

The application uses **Continue with Google** through **Supabase Auth**.

There is no traditional email-and-password registration flow in the current login design. Users authenticate with a Google account.

## Intended QCU student audience

QCU Student Planner is designed for students of Quezon City University. The login page communicates the expected account naming format:

`lastname.firstname.middlename@gmail.com`

This format is an access convention used by the application. A Gmail address or matching name format alone does not establish official QCU enrollment or identity.

The application does not ask users to provide a QCU student number as part of the intended access process. Account access is handled through administrator review.

## Account approval workflow

The general workflow is:

1. A user selects **Continue with Google**.
2. Supabase authenticates the Google account.
3. The application checks the user's profile and account status.
4. A new or unreviewed account may be marked **Pending**.
5. An administrator reviews the access request.
6. The administrator approves or rejects the request.
7. The application grants or denies protected access based on the account's status and role.

## Account statuses

| Status | Meaning |
|---|---|
| Pending | The account is waiting for administrator review. |
| Approved | The account has been approved for application access. |
| Rejected | The access request has not been approved. |
| Suspended | Access has been disabled by an authorized administrator. |

## Account roles

### Student

A student account is intended for normal use of the student-facing features, such as academic organization, tasks, notes, and available AI study tools.

### Administrator

An administrator account has access to authorized account-management and administrative functions. Administrative privileges must be restricted to accounts explicitly authorized by the project maintainers.

## If your account is pending

Wait for the administrator to review the request. Repeated sign-in attempts do not replace the approval process.

## If your account is rejected or suspended

Contact the project maintainers through the project's approved support channel. Do not attempt to access administrative functions or another user's account.

## Account safety

- Use your own Google account.
- Do not share your Google password.
- Do not use another student's account.
- Do not post private account details in public GitHub issues.
- Sign out on shared or public devices.

## Important limitation

Approval for QCU Student Planner is approval to use this independent project. It is not an official confirmation of enrollment, student status, or eligibility issued by Quezon City University.
