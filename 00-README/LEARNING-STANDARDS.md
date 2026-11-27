# How I Learn and Document Security

KhofiSec is where I keep my cybersecurity and application security learning. I'm using it to build my understanding through practice, not just to collect commands, screenshots, or write-ups.

My main interest is application security, especially web applications and APIs. Since I also work with Python and Django, I want to understand how vulnerabilities happen and how to prevent them when building real software. I'll also keep learning the foundations around networking, Linux, systems, and offensive security.

I'm still learning, and I want this repo to show that honestly. I should be able to explain what I did and why, not just paste a tool's output and call it a day.

## How I approach a lab

When I work on a lab, I try to follow this process:

1. **Understand the target:** What application, service, or concept am I testing? What am I allowed to do?
2. **Learn the idea:** Understand the vulnerability or security concept before reaching for tools.
3. **Try it out:** Reproduce the behaviour in a lab or on a system I own or have clear permission to test.
4. **Pay attention to what happens:** Record the requests, responses, commands, errors, and other useful observations.
5. **Find the reason:** Work out why the issue happens instead of stopping at the result.
6. **Think about the fix:** Explain how a developer or system administrator can prevent or reduce the problem.
7. **Write it in my own words:** Make notes I can come back to and understand without repeating the whole lab.

If I use a walkthrough, documentation, or help from another person, I can say so. I still need to understand the steps myself.

## What I want in my notes

I don't need every note to follow one strict template, but where it makes sense, I'll try to cover:

- **What I'm learning:** The topic and the problem I'm trying to understand.
- **The basics:** Important terms and how the relevant technology works.
- **My setup:** Tools, versions, lab environment, and assumptions.
- **What I tried:** The steps I took, including useful commands or requests.
- **What happened:** The actual output or behaviour I observed.
- **Why it happened:** The root cause, not just the name of the vulnerability.
- **How to fix it:** Practical defensive measures and secure coding examples.
- **What I learned:** Anything that surprised me, mistakes I made, and questions I still have.

I'll keep notes readable and use screenshots, diagrams, or code snippets when they help explain something. I don't want to add material just to make a page look bigger.

## My application security focus

For web applications and APIs, I want to get comfortable with areas such as:

- Authentication and session management.
- Authorization, access control, and IDOR/BOLA.
- Input handling and injection vulnerabilities.
- SQL injection and safe database queries.
- Cross-site scripting and output encoding.
- JWT and API security mistakes.
- Rate limiting and abuse prevention.
- Secure configuration and handling of secrets.

I also want to connect what I learn to real development. For example, when I study an authorization issue, I should be able to explain what the mistake looks like in a Django or Django REST Framework application and how I would fix it.

## Offensive practice and responsible use

I want to understand how attacks work because that helps me recognise and prevent them. But I will only test systems I own, intentionally vulnerable labs, CTF environments, or systems where I have explicit permission.

I'll respect the rules of training platforms and responsible disclosure requirements. I won't use these notes as an excuse to test random websites or access someone else's data.

I also won't commit passwords, tokens, private keys, personal data, or real credentials. If a screenshot or example contains sensitive information, I'll remove or hide it before publishing.

## How I'll know I'm making progress

I don't want to measure progress by the number of tools I've installed or commands I've memorised.

I want to be able to explain a vulnerability in plain language, reproduce it safely, understand the root cause, show the impact, and recommend a fix. For defensive topics, I should be able to explain how I would check that the fix actually works.

Some labs will be simple and some will take me a while. I'll record the mistakes and lessons along the way instead of pretending every attempt worked the first time.

This is a record of my learning journey. The goal is to become a better security-minded software engineer, one concept and one practical lab at a time.
