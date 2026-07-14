# Production Deployment Checklist

Use this checklist before deploying Waveform to production.

## Security

- [ ] Generate a strong `JWT_SECRET` (use: `openssl rand -base64 32`)
- [ ] Set unique, strong database password
- [ ] Rotate AWS access keys (create new ones for production only)
- [ ] Enable HTTPS/SSL on frontend and backend
- [ ] Set `CORS_ORIGIN` to match your exact frontend domain
- [ ] Review and update CORS headers in backend
- [ ] Implement rate limiting on API endpoints
- [ ] Add request validation middleware
- [ ] Enable CSRF protection if forms are used
- [ ] Review file upload restrictions (file types, sizes)
- [ ] Sanitize user inputs in release metadata

## Database

- [ ] Switch from SQLite to PostgreSQL in `prisma/schema.prisma`
- [ ] Update `DATABASE_URL` to production Postgres instance
- [ ] Enable automated backups (daily minimum)
- [ ] Test database restore procedure
- [ ] Set up slow query logging
- [ ] Create database user with minimal necessary permissions
- [ ] Run `npx prisma migrate deploy` on production
- [ ] Run `npx prisma db seed` or create admin user manually
- [ ] Verify database connection pooling is configured

## File Storage

- [ ] Create S3 bucket with private ACLs
- [ ] Configure bucket versioning (optional but recommended)
- [ ] Set up bucket lifecycle policies (archive old files after N days)
- [ ] Create IAM user with S3-only permissions (no other AWS access)
- [ ] Update `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
- [ ] Test file upload to S3
- [ ] Test file retrieval from S3
- [ ] Configure CloudFront CDN for faster file delivery (optional)

## Frontend

- [ ] Build: `npm run build` — check for warnings
- [ ] Set `VITE_API_URL` to production backend URL
- [ ] Test all user flows (login, upload, submit, view status)
- [ ] Verify HTTPS works
- [ ] Test on multiple browsers (Chrome, Firefox, Safari, Edge)
- [ ] Test on mobile devices
- [ ] Check that images, fonts, and assets load correctly
- [ ] Verify error messages display properly
- [ ] Test with network throttling (simulate slow connections)

## Backend

- [ ] Set `NODE_ENV=production`
- [ ] Enable gzip compression in middleware
- [ ] Set up structured logging (not just console.log)
- [ ] Increase database connection pool size
- [ ] Add health check endpoint for monitoring
- [ ] Test API endpoints with production database
- [ ] Verify file upload size limits are reasonable
- [ ] Check that error responses don't leak sensitive info
- [ ] Test graceful shutdown (SIGTERM handling)
- [ ] Add monitoring/alerting for errors and failed uploads

## Deployment Platform

- [ ] Create accounts (Render, Railway, Fly, AWS, etc.)
- [ ] Set up billing alerts
- [ ] Configure auto-scaling if needed
- [ ] Enable monitoring dashboards
- [ ] Set up log aggregation
- [ ] Configure error tracking (Sentry, Rollbar, etc.)
- [ ] Test CI/CD pipeline (GitHub Actions, GitLab CI, etc.)
- [ ] Set up health checks for uptime monitoring
- [ ] Configure SSL/TLS certificates (auto-renewal enabled)
- [ ] Set up domain DNS records correctly

## Monitoring & Alerts

- [ ] Set up email alerts for critical errors
- [ ] Monitor disk space on file storage
- [ ] Monitor database connection count
- [ ] Monitor API response times
- [ ] Monitor 5xx error rates
- [ ] Monitor failed upload attempts
- [ ] Set up uptime monitoring (Pingdom, UptimeRobot, etc.)

## Admin Panel

- [ ] Test admin login works
- [ ] Test release status pipeline (SUBMITTED → IN_REVIEW → etc.)
- [ ] Test release rejection with notes
- [ ] Test that artists receive status update notifications
- [ ] Verify pagination works for large lists
- [ ] Test filtering/searching functionality

## Documentation

- [ ] Update README with production URLs
- [ ] Document how to scale infrastructure
- [ ] Document backup and restore procedures
- [ ] Document how to add new admin users
- [ ] Create runbook for common incidents
- [ ] Document distribution service integration path

## Final Tests

- [ ] Create test artist account and upload a release
- [ ] Submit release through the pipeline
- [ ] Receive notifications as admin
- [ ] Approve/reject release as admin
- [ ] Verify artist sees status updates
- [ ] Test that files are stored in S3, not locally
- [ ] Verify CORS works correctly
- [ ] Test logout and re-login

## Post-Deployment

- [ ] Monitor error logs for first 24 hours
- [ ] Check database query performance
- [ ] Verify backups are running
- [ ] Document any manual setup steps taken
- [ ] Set up on-call rotation for alerts
- [ ] Share production URLs with team
- [ ] Brief team on incident response procedures

---

**Do not deploy to production until all items above are checked.** ✓
