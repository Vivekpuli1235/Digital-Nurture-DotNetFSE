# Question 4: Validate JWT Token Expiry and Handle Unauthorized Access

**Scenario:**
You want to handle expired or invalid tokens gracefully.

**Steps:**
1. Configure JWT bearer events.
2. Return custom messages for unauthorized access.

```csharp
options.Events = new JwtBearerEvents
{
    OnAuthenticationFailed = context =>
    {
        if (context.Exception.GetType() == typeof(SecurityTokenExpiredException))
        {
            context.Response.Headers.Add("Token-Expired", "true");
        }
        return Task.CompletedTask;
    }
};
```
