1. Using DTO and whitelist only allowed fields

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe({
    // White list only allowed files
    whitelist: true,
    forbidNonWhitelisted: true,
    // Transform to our wanted type
    transform: true,
  }))
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```
