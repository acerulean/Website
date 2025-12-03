# Migration Plan: Migrate Full App to Vercel Project

## Approved Plan
- Copy all custom database migrations to vercel-project/database/migrations
- Copy all models to vercel-project/app/Models
- Copy all controllers to vercel-project/app/Http/Controllers
- Copy all views to vercel-project/resources/views
- Copy routes/web.php to vercel-project/routes/web.php
- Copy seeders and factories to vercel-project/database/
- Copy public assets to vercel-project/public/assets
- Copy resources (CSS/JS) to vercel-project/resources/
- Update vercel-project/composer.json to match main project dependencies
- Handle authentication (replace Breeze with custom auth from main project)
- Update package.json if needed

## Execution Steps
- [ ] Copy custom migrations
- [ ] Copy models
- [ ] Copy controllers
- [ ] Copy views
- [ ] Copy routes
- [ ] Copy seeders and factories
- [ ] Copy public assets
- [ ] Copy resources (CSS/JS)
- [ ] Update composer.json
- [ ] Handle authentication replacement
- [ ] Update package.json
- [ ] Test migration completeness
