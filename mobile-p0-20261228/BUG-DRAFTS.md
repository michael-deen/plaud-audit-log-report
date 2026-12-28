## [Mobile] [Shared with me] : Workspace-access row missing from Team Share sheet

Not filed (draft ready).

### Summary

Team recording owners cannot find the workspace-access row shown in A-I1 and A-I2. The same-workspace web Share sheet shows it.

### Environment

Mobile, staging https://web-staging.plaud.ai (backend api-test.plaud.ai)

iPhone 17 Pro / iOS 27.3 / 4.9.101 (910) and Android emulator / Android 15 / 4.9.101 (1270)

Workspace: QA Team Workspace (ws_f2BZsB3Tnq)

Owner: qaplaud+5, user ID d9a9f35854624b56bcb87d4eb1af134c (empty sheet); qaplaud+1, user ID c4a76f5eb7f143bcaf92105f334e9883 (invited sheet)

### Steps

1. Open an own Team recording.
2. Open Share, with no invitees or with existing invitees.

### Expected

Show Anyone in workspace / Only invited above Owner.

### Actual

The workspace-access row is missing on iOS and Android.

Video: repro-frames/android-share-sheet/repro.mp4

## [Mobile] [Shared with me] : Location picker omits Shared with me count and peer layout

Not filed (draft ready).

### Summary

Shared with me lacks its recording count and appears before the Team files group instead of the peer layout in A-S2.

### Environment

Mobile, staging https://web-staging.plaud.ai (backend api-test.plaud.ai)

iPhone 17 Pro / iOS 27.3 / 4.9.101 (910) and Android emulator / Android 15 / 4.9.101 (1270)

Workspace: QA Team Workspace (ws_f2BZsB3Tnq)

Owner: qaplaud+1, user ID c4a76f5eb7f143bcaf92105f334e9883; Recipient: qaplaud+5, user ID d9a9f35854624b56bcb87d4eb1af134c

### Steps

1. Open Search → Location.
2. Collapse My files.

### Expected

My files, Team files and Shared with me appear as top-level peers with counts.

### Actual

Both platforms show Shared with me without a count, between My files and Team files.

Video: repro-frames/android-location-final/repro.mp4

## [Mobile] [Shared with me] : Public share row omits Public link label

Not filed (draft ready).

### Summary

A Personal public share appears in Shared with me with only its date and duration.

### Environment

Mobile, staging https://web-staging.plaud.ai (backend api-test.plaud.ai)

iPhone 17 Pro / iOS 27.3 / 4.9.101 (910) and Android emulator / Android 15 / 4.9.101 (1270)

Workspace: QA Team Workspace (ws_f2BZsB3Tnq)

Personal sharer: qa-pre-us-nht5wyim, user ID fb52f5611f0b4799910c5b7f3b6b9869; Recipient: qaplaud+5, user ID d9a9f35854624b56bcb87d4eb1af134c

### Steps

1. Open a Personal public share link while signed in.
2. Open Library → Shared with me.

### Expected

The row attribution reads Public link.

### Actual

iOS and Android omit Public link; only date and duration appear.

Video: repro-frames/android-public/repro.mp4

## [Mobile] [Shared with me] : Move confirm omits outside-Project access-loss warning

Not filed (draft ready).

### Summary

The move confirmation omits the required access-loss line when Keep a copy is off.

### Environment

Mobile, staging https://web-staging.plaud.ai (backend api-test.plaud.ai)

iPhone 17 Pro / iOS 27.3 / 4.9.101 (910) and Android emulator / Android 15 / 4.9.101 (1270)

Workspace: QA Team Workspace (ws_f2BZsB3Tnq)

Owner: qaplaud+1, user ID c4a76f5eb7f143bcaf92105f334e9883; Recipient: qaplaud+5, user ID d9a9f35854624b56bcb87d4eb1af134c

### Steps

1. Share an own recording with a General member and three people outside General.
2. Open Move to folder → General → Move.
3. Turn Keep a copy in My files off.
4. Cancel both sheets.

### Expected

Show Anyone outside "General" will lose access. No recipient names or counts.

### Actual

Both platforms omit the line. The move was canceled and invitations remained unchanged.

Video: repro-frames/android-move-warning/repro.mp4

## [iOS] [Shared with me] : Pull refresh does not fetch restored invitation

Not filed — provisional; retest with request logs required.

### Summary

Restoring an invitation while the shared list remains open does not appear after pull refresh. Reopening the list fetches it.

### Environment

iOS, staging https://web-staging.plaud.ai (backend api-test.plaud.ai)

iPhone 17 Pro / iOS 27.3 / 4.9.101 (910)

Workspace: QA Team Workspace (ws_f2BZsB3Tnq)

Owner: qaplaud+1, user ID c4a76f5eb7f143bcaf92105f334e9883; Recipient: qaplaud+5, user ID d9a9f35854624b56bcb87d4eb1af134c

### Steps

1. Open Shared with me with the QA recording absent.
2. Restore its invitation as owner.
3. Pull down to refresh.
4. Leave and reopen Shared with me.

### Expected

The recording appears after refresh.

### Actual

It remains absent after refresh, then appears after re-entry.

Video: repro-frames/ios-refresh-states/repro.mp4
