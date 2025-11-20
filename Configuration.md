```markdown
# Configuration

Document configuration options, environment variables, and defaults.

## Environment Variables

- `PORT` — port the server listens on (default: `3000`)
- `NODE_ENV` — `development|production`
- `DATABASE_URL` — connection string for the primary database
- `JWT_SECRET` — secret used to sign JWTs

## Example `.env`
```

PORT=3000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/mydb
JWT_SECRET=change-me

```

Add instructions for optional configuration files, secrets management, and deployment-specific settings.
```
