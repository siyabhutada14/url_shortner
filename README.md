# url_shortner
# URL Shortener

A backend service that converts long URLs into short links and redirects visitors,
with caching, rate limiting and click analytics.

## Planned features
- Shorten a URL and redirect from a short code
- URL validation and error handling
- Indexed database lookups
- LRU cache for popular links
- Rate limiting
- Click analytics
- User accounts (JWT)
- Link expiry

## Tech stack
Node.js, Express, PostgreSQL

## API (planned)
| Method | Endpoint | Description |
|---|---|---|
| POST | /shorten | Create a short link from a long URL |
| GET | /:code | Redirect to the original URL |
| GET | /stats/:code | Click statistics for a link |

