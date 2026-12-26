![MedCore — HOSPITAL OPERATIONS](docs/portfolio/cover.svg)

# MedCore | Hospital Management System

`ASP.NET Core MVC` &nbsp; `SQL Server` &nbsp; `React` &nbsp; `EF Core`

MedCore is a hospital-operations portfolio application that explores role-oriented user journeys, administrative workflows and clinical record management. It is not a validated clinical product.

[Explore the implementation](#explore-the-implementation) · [Local development](#local-development) · [Scope](#scope) · [Portfolio](https://github.com/regvedpande)

---

## At a glance

| Application showcase | What to explore |
| :--- | :--- |
| **Admin and doctor views** | Patient workflows |
| **Relational data** | See the implementation and project-specific notes below. |

## Explore the implementation

| Area | Source |
| --- | --- |
| Main application | [EnterpriseHospitalManagement](EnterpriseHospitalManagement) |
| Administrative screens | [Admin area](EnterpriseHospitalManagement/Areas/Admin/Views) |
| Doctor screens | [Doctor area](EnterpriseHospitalManagement/Areas/Doctor/Views) |
| Patient screens | [Patient area](EnterpriseHospitalManagement/Areas/Patient/Views) |
| Web frontend | [frontend](frontend) |
| Deployment configuration | [Dockerfile](Dockerfile) · [Deployment guide](DEPLOYMENT_GUIDE.md) |

## Local development

Open [EnterpriseHospitalManagement.sln](EnterpriseHospitalManagement.sln) with the required .NET SDK. Review the project files and deployment guide for service dependencies. Configure local database and AI-service credentials through environment variables or user secrets. Use synthetic patient data.

```bash
dotnet restore EnterpriseHospitalManagement.sln
dotnet build EnterpriseHospitalManagement.sln
```

## Scope

The source demonstrates application structure and workflows. Clinical safety, privacy compliance, availability and security require independent validation before real-world use.

---

<sub>Regved Pande · [Engineering portfolio](https://github.com/regvedpande)</sub>
