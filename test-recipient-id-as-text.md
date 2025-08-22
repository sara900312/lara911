# Testing Guide: recipient_id as TEXT

This guide helps verify that store notifications work correctly with recipient_id as TEXT instead of UUID.

## Changes Made

✅ **Realtime Filter Quoting**: Updated all realtime subscription filters to properly quote recipient_id values:
- `recipient_id=eq.${recipientId}` → `recipient_id=eq.'${recipientId.replace(/'/g, "''")}'`

✅ **Service Worker Updates**: Updated Service Worker to handle recipient_id in push notifications

✅ **Documentation**: Updated comments and placeholders to accept TEXT format instead of assuming UUID

✅ **Edge Functions Compatibility**: Ensured all Edge Functions calls handle recipient_id as TEXT

## Test Cases

### 1. Test with UUID format (should still work)
```javascript
// Test store notification with UUID
const uuidStoreId = "12345678-1234-1234-1234-123456789abc";
await storeNotificationService.notifyNewOrder(
  uuidStoreId,
  "ORD-123",
  "أحمد محمد",
  "order-456"
);
```

### 2. Test with phone number (new capability)
```javascript
// Test store notification with phone number
const phoneStoreId = "+966501234567";
await storeNotificationService.notifyNewOrder(
  phoneStoreId,
  "ORD-124",
  "فاطمة علي",
  "order-457"
);
```

### 3. Test with custom store ID (new capability)
```javascript
// Test store notification with custom ID
const customStoreId = "store-riyadh-branch-001";
await storeNotificationService.notifyNewOrder(
  customStoreId,
  "ORD-125",
  "خالد أحمد",
  "order-458"
);
```

### 4. Test with special characters (should be escaped properly)
```javascript
// Test store notification with special characters
const specialStoreId = "store's-special-id";
await storeNotificationService.notifyNewOrder(
  specialStoreId,
  "ORD-126",
  "نورا سالم",
  "order-459"
);
```

## Manual Testing Steps

### Step 1: Test Database Operations
1. Go to `/admin-notifications-test` page
2. Try creating notifications with different recipient_id formats:
   - UUID: `12345678-1234-1234-1234-123456789abc`
   - Phone: `+966501234567`
   - Email: `store@example.com`
   - Custom: `store-branch-001`

### Step 2: Test Realtime Subscriptions
1. Open Store Notification Bell component
2. Verify that realtime subscriptions work with different recipient_id formats
3. Check browser console for any filter errors

### Step 3: Test Edge Functions
1. Use Edge Function debugger pages
2. Test with `x-store-id` header containing different formats:
   - UUID
   - Phone number
   - Custom string ID

### Step 4: Test Service Worker
1. Enable browser notifications
2. Send push notifications with different recipient_id values
3. Verify notifications are tagged and handled correctly

## Expected Behavior

✅ **Database**: All recipient_id formats should be stored successfully in `notifications` table (TEXT column)

✅ **Realtime**: Subscriptions should work with any recipient_id format without filter parsing errors

✅ **Edge Functions**: Should accept and process any text-based store ID in headers

✅ **Service Worker**: Should handle recipient_id in push notification data

## Error Checking

### Common Issues Fixed:
- ❌ **Before**: `recipient_id=eq.store's-id` (breaks on single quote)
- ✅ **After**: `recipient_id=eq.'store''s-id'` (properly escaped)

- ❌ **Before**: Comments assumed "must be UUID"
- ✅ **After**: Comments accept "UUID or any text identifier"

### Monitoring:
- Check browser console for realtime filter errors
- Monitor Edge Function logs for header parsing issues
- Verify database operations complete without type errors

## Database Schema Verification

The `notifications` table should have:
```sql
CREATE TABLE notifications (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  recipient_id TEXT NOT NULL,  -- ✅ TEXT allows any string
  recipient_type TEXT NOT NULL CHECK (recipient_type IN ('admin', 'store', 'customer')),
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  order_id TEXT,
  read BOOLEAN DEFAULT FALSE,
  sent BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

## Integration Points

All these systems now support TEXT recipient_id:

1. **Central Notification Manager** - ✅ Updated
2. **Store Notification Service** - ✅ Updated  
3. **Enhanced Notification Service** - ✅ Updated
4. **Realtime Channel Manager** - ✅ Updated
5. **Service Worker** - ✅ Updated
6. **Store Notification Bell UI** - ✅ Updated

## Success Criteria

The update is successful when:

✅ Store notifications work with UUID format (backward compatibility)
✅ Store notifications work with phone numbers
✅ Store notifications work with custom string IDs
✅ Realtime subscriptions work without filter errors
✅ Edge Functions accept any text-based store ID
✅ No console errors related to recipient_id validation
✅ Push notifications handle recipient_id correctly

## Rollback Plan

If issues occur, you can revert using the checkpoint:
```bash
# Use the Revert tool with checkpoint: cgen-93983
```

This will restore the system to the state before these changes.
