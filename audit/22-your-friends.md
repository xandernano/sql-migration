# Code audit mirror — 22-your-friends.md

Canonical copy embedded in [22-your-friends.md](./22-your-friends.md).

## Code audit & migration (per line)

Auto-generated — `python scripts/firestore_migration_audit.py && python scripts/firestore_audit_to_markdown.py`

**Cache tiers:** [CACHING-INFRA.md](./CACHING-INFRA.md) · **Local DB:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)

### Collection `22-friends`

- **SQL target:** `friend_circles, friend_circle_*`
- **Repository:** `FriendsRepository`
- **References:** 51 lines in 7 files

#### Domain SQL

**Read:**
```sql
SELECT * FROM friend_circles WHERE member_uids JSON contains ? — use json_each
```

**Write:**
```sql
INSERT OR REPLACE friend_circle_activity ...
```

**Dart watch:** `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)`  
**Dart write:** `friendsRepo.recordActivity(...); sendNudge(...); joinCircle(...)`  
**Cache (read):** L2 local mirror; optional L4 sync circles from cloud on app open  
**Cache (write):** L2; keep fire-and-forget pattern after program_items complete

**Efficiency:** Replace arrayContains query with local json_each on synced circles or membership join table.

#### `lib/custom_code/utils/friends_group_social_service.dart`

#### Line 10 — `reference`

```dart
class FriendsGroupSocialService {
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 11 — `reference`

```dart
FriendsGroupSocialService._();
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 110 — `reference`

```dart
debugPrint('FriendsGroupSocialService.displayNameForUser($uid): $e\n$st');
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 422 — `reference`

```dart
debugPrint('FriendsGroupSocialService.sendNudge: $e\n$st');
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 518 — `reference`

```dart
debugPrint('FriendsGroupSocialService.ensureDailySummary: $e\n$st');
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 539 — `reference`

```dart
debugPrint('FriendsGroupSocialService._settleNudgesForTask query: $e\n$st');
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 652 — `reference`

```dart
debugPrint('FriendsGroupSocialService.recordTaskCompletion: $e\n$st');
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 701 — `reference`

```dart
'FriendsGroupSocialService._recordForGroupTransaction($groupId): $e\n$st');
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### `lib/custom_code/utils/friends_nudge_inbox_service.dart`

#### Line 8 — `reference`

```dart
import '/custom_code/utils/friends_group_social_service.dart';
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 55 — `stream`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 76 — `stream`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 78 — `stream`

```dart
.collection(FriendsGroupSocialService.nudgesCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### `lib/custom_code/widgets/friends_group_invite_landing_widget.dart`

#### Line 6 — `reference`

```dart
import '/custom_code/utils/friends_group_social_service.dart';
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 45 — `reference`

```dart
final result = await FriendsGroupSocialService.joinCircleGroup(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### `lib/custom_code/widgets/index.dart`

#### Line 11 — `reference`

```dart
export 'your_friends_groups_tool.dart' show YourFriendsGroupsTool;
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### `lib/custom_code/widgets/ouroboros_widget.dart`

#### Line 13870 — `reference`

```dart
if (widget.toolName == 'Your Friends') return const YourFriendsGroupsTool();
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### `lib/custom_code/widgets/success_scorecard.dart`

#### Line 24 — `reference`

```dart
import '/custom_code/utils/friends_group_social_service.dart';
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 380 — `reference`

```dart
unawaited(FriendsGroupSocialService.recordTaskCompletion(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### `lib/custom_code/widgets/your_friends_groups_tool.dart`

#### Line 19 — `reference`

```dart
import '/custom_code/utils/friends_group_social_service.dart';
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 154 — `stream`

```dart
stream: FriendsGroupSocialService.userDocRef(uid).snapshots(),
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 157 — `stream`

```dart
FriendsGroupSocialService.photoUrlFromUserRootDoc(snap.data?.data());
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 204 — `reference`

```dart
class YourFriendsGroupsTool extends StatefulWidget {
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 205 — `reference`

```dart
const YourFriendsGroupsTool({super.key});
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 208 — `reference`

```dart
State<YourFriendsGroupsTool> createState() => _YourFriendsGroupsToolState();
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 211 — `reference`

```dart
class _YourFriendsGroupsToolState extends State<YourFriendsGroupsTool> {
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 656 — `reference`

```dart
final result = await FriendsGroupSocialService.joinCircleGroup(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 704 — `reference`

```dart
await FriendsGroupSocialService.removeMemberDataOnLeave(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 1737 — `stream`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 1741 — `stream`

```dart
.collection(FriendsGroupSocialService.activityCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 1751 — `stream`

```dart
gref.collection(FriendsGroupSocialService.memberPointsCollection).snapshots().listen((snap) {
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 1758 — `stream`

```dart
.collection(FriendsGroupSocialService.nudgesCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2129 — `reference`

```dart
return FriendsGroupSocialService.buildDailyRecapPayload(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2166 — `stream`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2170 — `stream`

```dart
.collection(FriendsGroupSocialService.activityCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2177 — `stream`

```dart
.collection(FriendsGroupSocialService.nudgesCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2199 — `reference`

```dart
final stats = FriendsGroupSocialService.aggregateDayStatsFromDocs(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2206 — `reference`

```dart
_payload = FriendsGroupSocialService.buildDailyRecapPayload(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2216 — `reference`

```dart
final labels = await FriendsGroupSocialService.labelsForMemberUids(stats.keys);
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2219 — `reference`

```dart
_payload = FriendsGroupSocialService.buildDailyRecapPayload(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2955 — `reference`

```dart
FriendsGroupSocialService.ensureDailySummary(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 2965 — `collection_ref`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3017 — `stream`

```dart
.collection(FriendsGroupSocialService.dailySummariesCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3106 — `stream`

```dart
.collection(FriendsGroupSocialService.nudgesCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3206 — `stream`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3208 — `stream`

```dart
.collection(FriendsGroupSocialService.memberPointsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3322 — `reference`

```dart
future: FriendsGroupSocialService.displayNameForUser(memberUid),
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3366 — `stream`

```dart
.collection(FriendsGroupSocialService.groupsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3368 — `stream`

```dart
.collection(FriendsGroupSocialService.memberPointsCollection)
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.watchMyCircles(recordId); friendsRepo.watchDayRecap(circleId, planDate)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open → implement as L2 Drift watch (see CACHING-INFRA.md) |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3399 — `reference`

```dart
'Totals update live when someone completes a task or goal here (+${FriendsGroupSocialService.nudgeRewardPoints} pt when a nudge you sent is settled).',
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3639 — `reference`

```dart
final n = await FriendsGroupSocialService.displayNameForUser(uid);
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |

#### Line 3679 — `reference`

```dart
await FriendsGroupSocialService.sendNudge(
```

| | |
|---|---|
| **Repository** | `FriendsRepository` |
| **SQL tables** | `friend_circles, friend_circle_activity, friend_circle_nudges, friend_circle_member_points, friend_circle_day_recaps` |
| **Dart swap** | `friendsRepo.getMemberPoints(circleId, memberUid)` |
| **SQL** | See domain SQL block above |
| **Cache** | L2 local mirror; optional L4 sync circles from cloud on app open |
| **Efficiency** | Replace arrayContains query with local json_each on synced circles or membership join table. |
