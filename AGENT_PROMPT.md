# 🤖 Citrus Notification Service

**Time**: 6-8 hrs | **Tech**: Kotlin/Ktor + Firebase + SendGrid + Twilio | **Priority**: 🔴 HIGH

## Check
```bash
[ -f ".claude-agent-completed" ] && cat .claude-agent-completed && exit 0
```

## Mission
Unified notification service: push (mobile), email, SMS, webhooks.

## Features

### 1. Push Notifications (Firebase CM)
- POST `/api/notifications/push` - Send push to device
- POST `/api/notifications/push/topic` - Send to topic (all users of workspace)
- Device token management
- Topics: user-specific, workspace-specific, all-users

### 2. Email Notifications (SendGrid)
- POST `/api/notifications/email` - Send email
- Templates: welcome, receipt-uploaded, approval-needed, budget-alert, weekly-digest
- HTML + plain text versions
- Unsubscribe links

### 3. SMS Notifications (Twilio - optional)
- POST `/api/notifications/sms` - Send SMS
- Use cases: 2FA codes, critical alerts, spending thresholds

### 4. Webhook Notifications
- POST `/api/notifications/webhook` - Send to custom webhook
- For Zapier, IFTTT, custom integrations

### 5. Notification Preferences
- GET `/api/notifications/preferences` - User preferences
- PUT `/api/notifications/preferences` - Update
- Per-channel (push, email, SMS) and per-event toggles

### 6. Notification Types & Triggers

| Event | Push | Email | SMS | Webhook |
|-------|------|-------|-----|---------|
| Receipt uploaded | ✅ | ✅ | ❌ | ✅ |
| Approval needed | ✅ | ✅ | ❌ | ✅ |
| Receipt approved/rejected | ✅ | ✅ | ❌ | ❌ |
| Comment/mention | ✅ | ✅ | ❌ | ❌ |
| Budget alert (80%, 100%) | ✅ | ✅ | ✅ | ✅ |
| Weekly digest | ❌ | ✅ | ❌ | ❌ |
| Monthly report | ❌ | ✅ | ❌ | ❌ |
| Unusual spending detected | ✅ | ✅ | ✅ | ✅ |
| Receipt expiration | ✅ | ✅ | ❌ | ❌ |
| New team member | ✅ | ✅ | ❌ | ❌ |

### 7. Digest Emails
- Daily digest (receipts uploaded today)
- Weekly digest (spending summary, top categories, alerts)
- Monthly report (full analytics, charts)
- Scheduled via APScheduler or Quartz

### 8. Notification History
- GET `/api/notifications/history` - Past notifications
- Filter by: user, type, channel, date
- Status: sent, delivered, failed, opened (email), clicked

## API Structure
```kotlin
@Serializable
data class NotificationRequest(
    val userId: String,
    val type: NotificationType,
    val channels: List<NotificationChannel>,
    val title: String,
    val body: String,
    val data: Map<String, String> = emptyMap(),
    val priority: Priority = Priority.NORMAL
)

enum class NotificationType {
    RECEIPT_UPLOADED, APPROVAL_NEEDED, APPROVED, REJECTED,
    COMMENT, MENTION, BUDGET_ALERT, WEEKLY_DIGEST,
    UNUSUAL_SPENDING, RECEIPT_EXPIRING, TEAM_INVITE
}

enum class NotificationChannel {
    PUSH, EMAIL, SMS, WEBHOOK
}

enum class Priority {
    LOW, NORMAL, HIGH, CRITICAL
}
```

## Email Templates (SendGrid Dynamic)
```handlebars
<!-- approval-needed.html -->
<h2>Approval Needed</h2>
<p>Hi {{userName}},</p>
<p>A receipt from {{merchant}} for {{amount}} needs your approval.</p>
<a href="{{approvalLink}}">Review Receipt</a>

<!-- weekly-digest.html -->
<h2>Your Week in Spending</h2>
<p>Total: {{totalSpent}}</p>
<p>Receipts: {{receiptCount}}</p>
<h3>Top Categories:</h3>
<ul>
  {{#each topCategories}}
  <li>{{name}}: {{amount}}</li>
  {{/each}}
</ul>
```

## Dependencies
```kotlin
dependencies {
    // Firebase
    implementation("com.google.firebase:firebase-admin:12.0.0")
    
    // SendGrid
    implementation("com.sendgrid:sendgrid-java:4.10.2")
    
    // Twilio (optional)
    implementation("com.twilio.sdk:twilio:10.0.0")
    
    // Scheduling
    implementation("org.quartz-scheduler:quartz:2.3.2")
}
```

## Environment Variables
```env
FIREBASE_PROJECT_ID=citrusreceipts
FIREBASE_CREDENTIALS_PATH=./firebase-adminsdk.json
SENDGRID_API_KEY=SG.xxxxx
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_PHONE_NUMBER=+1234567890
```

## Routes
```kotlin
fun Route.notificationRoutes() {
    route("/api/notifications") {
        post("/push") { /* Send push */ }
        post("/email") { /* Send email */ }
        post("/sms") { /* Send SMS */ }
        post("/webhook") { /* Send to webhook */ }
        
        get("/preferences") { /* Get user prefs */ }
        put("/preferences") { /* Update prefs */ }
        
        get("/history") { /* Notification log */ }
    }
}
```

## Scheduled Jobs
```kotlin
// Weekly digest - Sundays 8am
@Scheduled(cron = "0 0 8 ? * SUN")
fun sendWeeklyDigest() {
    val users = getAllActiveUsers()
    users.forEach { user ->
        val digest = generateWeeklyDigest(user)
        sendEmail(user, "weekly-digest", digest)
    }
}

// Budget alerts - Daily
@Scheduled(cron = "0 0 9 * * ?")
fun checkBudgets() {
    val workspaces = getAllWorkspaces()
    workspaces.forEach { ws ->
        val usage = calculateBudgetUsage(ws)
        if (usage >= 0.8) {
            notifyTeam(ws, "budget-alert-80", usage)
        }
    }
}
```

## Success
- [ ] Push notifications via Firebase
- [ ] Email via SendGrid with templates
- [ ] SMS via Twilio (optional)
- [ ] Webhook delivery
- [ ] User preferences management
- [ ] All notification types implemented
- [ ] Digest emails scheduled
- [ ] Budget alerts functional
- [ ] Notification history tracking
- [ ] Retry logic for failures
- [ ] Rate limiting per user

## Done
```bash
cat > .claude-agent-completed << 'EOF'
✅ Notification Service Complete
- Push, email, SMS, webhook support
- 11+ notification types
- User preferences
- Scheduled digests
- Budget alerts
- Comprehensive history
Next: ./gradlew run (port 8083)
EOF
git add . && git commit -m "🍊 Notification Service" && git push origin main
```
