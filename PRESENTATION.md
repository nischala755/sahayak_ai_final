# SAHAYAK AI: demo walkthrough

## Opening

SAHAYAK AI is a classroom-support prototype for teachers who need a practical response to a teaching difficulty. It combines structured teaching playbooks, reusable resources, and role-based dashboards.

## 1. Teacher workflow

Sign in as `priya` with `demo123`. Browse a quick fix, then submit a question such as “How can I explain fractions to a class using paper and stones?”

Explain the playbook's four parts: suggested dialogue, activity, classroom management, and an understanding check. Open the mind map to show how the same guidance can be explored visually.

A cached or keyword-matched quick fix may answer the request. Other requests use Groq when configured, with a template fallback if generation is unavailable. Do not describe a fallback response as a live AI result.

## 2. Supporting roles

Sign in as `amit` and then `rekha`, both with `demo123`, to explore the CRP and DIET dashboards. Explain that the dashboard figures illustrate possible workflows using demonstration data.

## 3. Technical discussion

- React and FastAPI separate the interface from application logic.
- Pydantic models define API request and response structures.
- Groq requests are asynchronous and credentials remain on the backend.
- Local keyword retrieval and optional Redis caching support response reuse.
- Browser caching supports previously available content.
- The current in-memory data store makes the prototype easy to demonstrate but does not provide durable persistence.

## Close

The prototype demonstrates the teacher-support workflow. The next engineering priorities are a verified deployment, durable storage, stronger authentication, integration tests, and measured multilingual evaluation.

Avoid presenting latency targets, dashboard projections, or learning-impact figures as measured results.
