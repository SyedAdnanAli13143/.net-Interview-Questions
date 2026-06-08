# Behavioral Questions & Interviewer Strategy
## AKSiQ Interview — Interviewer: Mirza M. (Principal Lead, 13+ yrs .NET, Azure Certified)

---

## KNOW YOUR INTERVIEWER

| Detail | Info |
|--------|------|
| **Name** | Mirza M. |
| **Title** | Principal Lead at AKSiQ (since May 2026) |
| **Experience** | 13+ years (7.5 years at ALEC Dubai as Senior Full Stack .NET Dev) |
| **Certifications** | Azure Developer, Azure Data, Azure Fundamentals, Power Platform |
| **Skills** | C#, ASP.NET Core/MVC, EF Core, LINQ, SQL/Cosmos/Mongo, Angular, React |
| **Also knows** | Power Automate, SSIS, SSRS, Power BI, AI-assisted development (Copilot/ChatGPT) |

### What This Means For You

- He's DEEPLY technical in .NET — don't bluff on C# or ASP.NET questions
- He's worked in Dubai enterprise environments — he values clean code and architecture
- He's Azure certified — expect Azure-related questions
- He knows Angular AND React — might ask frontend questions
- He uses AI tools — he'll appreciate that you use Claude Code
- He JUST became Principal Lead — he's building his team and will judge if you can work at senior level

---

## KNOW THE COMPANY

| Detail | Info |
|--------|------|
| **Company** | AKSiQ — RegTech company for banking industry |
| **Products** | Trade iQ (AML monitoring), Identity X (KYC biometric auth) |
| **Clients** | 19+ banks, 30+ enterprise clients, 12 countries |
| **Offices** | Dover (USA) + Karachi (Pakistan) |
| **Industry** | Financial compliance, anti-money laundering, trade finance |

**Why this matters:** Their software handles banking compliance — security, accuracy, and audit trails are CRITICAL. Mention these values in your answers.

---

## "TELL ME ABOUT YOURSELF" (60 seconds)

> "I'm Adnan Ali, a software engineer with 4+ years of experience building backend systems and AI-powered applications.
>
> Currently at CodeForce, I build enterprise .NET microservices using Dapr, .NET Aspire, Docker, and AKS. Before this, at Inseyab, I built production AI systems using RAG pipelines, LangChain, and FastAPI.
>
> My core strengths are C#/.NET Core, ASP.NET Web API, Entity Framework Core, SQL Server, and microservices architecture. I've also worked with Angular on the frontend.
>
> I'm interested in AKSiQ because your products handle banking compliance — Trade iQ and Identity X — which requires exactly the kind of reliable, secure, well-architected systems I enjoy building."

---

## BEHAVIORAL QUESTIONS

### Q1: "Tell me about a challenging technical project"

> "At Inseyab, our Virtual Advisor chatbot initially had 60% retrieval accuracy — users weren't getting relevant answers. I diagnosed the issue: our fixed-size document chunking was splitting important context across chunks. I implemented recursive chunking with 50-token overlap and switched embedding models. Accuracy improved to 89%. The key lesson was that in AI systems, data quality and retrieval matter more than the model itself."

### Q2: "How do you handle tight deadlines?"

> "At CodeForce, we had a client demo in one week but the order processing service had a critical bug. I prioritized by breaking the problem into must-fix vs nice-to-have. I focused on the core fix first, wrote targeted tests for the specific issue, and deployed the fix in 2 days. For the remaining time, I added monitoring to catch similar issues early. The demo went well."

### Q3: "Tell me about a time you disagreed with a teammate"

> "At CodeForce, a colleague wanted to use a monolithic database for all microservices. I believed each service should own its data. Instead of arguing, I prepared a comparison showing the coupling risks and scaling limitations of shared databases. We discussed it in a design review, and the team agreed to go with separate databases. I focus on data and trade-offs, not opinions."

### Q4: "How do you ensure code quality?"

> "Multiple layers: I follow SOLID principles and clean architecture patterns. I write unit tests for business logic with 80%+ coverage. All code goes through pull request reviews where we check correctness, security, and performance. We use SonarQube for static analysis and our CI pipeline runs all tests before allowing merge."

### Q5: "What's your biggest weakness?"

> "I sometimes spend too much time researching the perfect solution before starting. I've been working on this by setting time limits — 30 minutes to research, then go with the best option and iterate. In practice, shipping something good and improving it is better than waiting for perfect."

### Q6: "Where do you see yourself in 3 years?"

> "Leading a team as a technical lead or architect. I want to be the person who designs systems and mentors junior developers. This role at AKSiQ is a step toward that — working on critical banking systems at a senior level, contributing to architecture decisions."

### Q7: "Why are you leaving your current job?" (Handle carefully — you were laid off)

> "CodeForce went through a restructuring that affected my role. I see it as an opportunity to find a role that's a better fit for where I want to grow. AKSiQ's work in financial compliance technology is exciting because it combines strong backend engineering with real-world impact."

**Key:** Don't badmouth CodeForce. Frame it positively as a new opportunity.

### Q8: "Why AKSiQ?"

> "Three reasons: First, AKSiQ works in RegTech for banking — building systems that handle AML compliance and KYC for 19+ banks across 12 countries. That's high-impact, critical software. Second, the tech stack matches my strengths — C#/.NET, SQL Server, Angular, Azure. Third, as a growing company, there's room to contribute meaningfully to architecture decisions, which is where I want to grow."

---

## QUESTIONS TO ASK MIRZA (Pick 2-3)

1. "What does the tech stack look like for Trade iQ and Identity X?"
2. "How is the engineering team structured? How many developers work on each product?"
3. "What would my first 3 months look like in this role?"
4. "How do you handle deployments for banking clients — what's the release process?"
5. "What development practices does the team follow — code reviews, CI/CD, testing?"
6. "What are the biggest technical challenges the team is facing right now?"

---

## INTERVIEW DAY CHECKLIST

```
Before:
  ☐ Test camera, mic, internet
  ☐ Clean background, good lighting
  ☐ Keep these prep files open (second monitor or printed)
  ☐ Have VS Code open in case of live coding
  ☐ Have water nearby

During:
  ☐ Listen carefully — don't rush to answer
  ☐ If you don't know → "I haven't worked with that directly, but based on my understanding..."
  ☐ Use YOUR project examples (CodeForce, Inseyab)
  ☐ When coding: think out loud, explain your approach
  ☐ For architecture questions: ask clarifying questions first

After:
  ☐ Thank Mirza for his time
  ☐ Send a brief follow-up thank you email to HR
```

---

## TOP 20 MOST LIKELY QUESTIONS FROM MIRZA

Based on his profile (13+ yrs .NET, Azure certs, full-stack, now Principal Lead building a team):

| # | Question | Prep File |
|---|---------|-----------|
| 1 | Tell me about yourself | Above |
| 2 | Explain DI lifetimes (Transient, Scoped, Singleton) | File 01 |
| 3 | How does the middleware pipeline work? | File 01, 02 |
| 4 | async/await — how does it work? Common mistakes? | File 01 |
| 5 | EF Core vs Dapper — when to use which? | File 03 |
| 6 | How do you write and run migrations? | File 03 |
| 7 | SQL indexing — what types, when to use? | File 04 |
| 8 | Optimize a slow SQL query | File 04 |
| 9 | Explain SOLID principles with examples | File 05 |
| 10 | What design patterns have you used? | File 05 |
| 11 | Clean Architecture — explain the layers | File 05 |
| 12 | Design a system (HLD) for an order management or AML system | File 06 |
| 13 | Microservices vs Monolith — when and why? | File 06 |
| 14 | JWT authentication flow — explain and code | File 07 |
| 15 | OWASP Top 10 — how do you secure an API? | File 07 |
| 16 | How do you write unit tests? Show an example | File 08 |
| 17 | CI/CD pipeline — explain your setup | File 09 |
| 18 | How do you do code reviews? What do you look for? | File 12 |
| 19 | How do you integrate third-party APIs? Error handling? | File 13 |
| 20 | Why AKSiQ? Why this role? | Above |

---

## SALARY NEGOTIATION (If Asked)

**If Mirza or HR asks "What's your expected salary?":**

> "I'm flexible and open to discussing based on the role's responsibilities and the company's range. Based on my experience and the market rate for senior .NET developers in Karachi, I'd be comfortable in the range of [your number] PKR per month. But I'm more focused on the right opportunity than a specific number."

**Don't give a number first if you can avoid it.** Ask: "What's the range for this role?" Let them go first.
