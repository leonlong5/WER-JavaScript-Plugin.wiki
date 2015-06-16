There are seven types of twenty-one eligible events that can be reported to FAS listed as below.

1. App LifeCycle
  * appStart
  * appEnd

2. HeartBeat
  * heartBeat

3. UserAction
  * Click (for desktop)
  * Touchstart (for tablet and mobile) 
  * Follow (how to report follow event)
  * Unfollow (how to report unfollow event)
  * FacebookShare (how to report facebookShare event)  
  * TwitterShare (how to report twitterShare event)
  * EmailShare (how to report EmailShare event)
  * CopyUrlShare (how to report copyUrlShare event)
  * Like (how to report like event)
4. Player
  * Start (how to report player start event)
  * Play (how to report player play event)
  * Resume (how to report player resume event)
  * Progress (how to report player progress event)
  * Pause (how to report player pause event)
  * End (how to report player end event)

5. Ad
  * Start (how to report ad start event)
  * Pause (how to report ad pause event)
  * End (how to report ad end event)

6. Search
  * Search (how to report search event)

7. Error
  * Error (how to report error event)

Among these events, there are four events are automatically reported by WER. They are appStart, appEnd, heartBeat and click. User can report the rest of events manually.


***

###  Report a Follow Event
**Description**: Fire the event when follows/unfollows a channel is called, user should make sure the follow/unfollow request is successful before this function is triggered. 

**Syntax**: `EventReportBuilder.reportFollow(follow_status, channel_id, video_id)`

**Parameters**:

follow_status
* Type: String
* A string indicate the follow status
* Value: follow or unfollow

channel_id
* Type: Number
* A number indicate the channel id

video_id
* Type: number
* A number indicate the video id
* Default value: ‐1

**Example**:
`EventReportBuilder.reportFollow(‘follow’, 10873, 3742)`


### Report a Share Event 
**Description**: Fire the event when user shares a video via facebookShare, twitterShare, emailVideo, copyUrl or like a video, user simply call this when a share function is triggered. 

**Syntax**: `EventReportBuilder.reportShare(Share_status, asset_id)` 

**Parameters**: 

share_status 
* Type : String 
* Value: selection from the list of facebookShare, twitterShare, emailShare, copyUrl and like Asset_id 
* Type: Number A number indicate the asset id 

**Example**: `EventReportBuilder.reportShare(‘facebookShare’, 1073)`

### Report a Video Play State Change Event 

**Description**: Fire the event while video play state changes; this function should be called when the play state is changed, the play state includes play, pause, start, resume, progress and end. 

**Syntax**: `EventReportBuilder.reportPlayState(video_status, offset, perceivedBandWidth, assetInfo.assetId)`

**Parameters**: 

video_status 
* Type: String 
* A string indicate the video status 
* Value : selection of play, pause, start, resume, progress and end, or a variable 

Offset 
* Type: number 
* A number indicate the current video progress coordinates from the beginning 

PerceivedBandWidth 
* Type: number A number indicate the perceived band width Default 
* Value : N/A 

Asset_id 
* Type: Number 
* A number indicate the asset id 

**Example**: `onBCPlayStateChanged(state){ EventReportBuilder.reportPlayState(‘play’, 12, 4650000, 1867); }`


### Report Ad Play State Change Event 

**Description**: Fire the event while ad play state changes; this function should be called when the play state is changed, the play state includes play, pause, and end. 

**Syntax**: `EventReportBuilder.reportAdState(ads_status, offset, perceivedBandWidth(), assetInfo.assetId)` 

**Parameters**: 

ads_status 
* Type: String 
* A string indicate the ads status 
* Value : selection of play, pause, and end, or a variable 

Offset 
* Type: number 
* A number indicate the current ads progress coordinates from the beginning 

PerceivedBandWidth 
* Type: number 
* A number indicate the perceived band width 
* Default value : N/A 

Asset_id 
* Type: Number 
* A number indicate the asset id 

**Example**: `EventReportBuilder. reportAdState (‘adStart’, 0, 4650000, 1867); `

### Report a Search Event 

**Description**: Fire the event when search function is triggered. 

**Syntax**: `EventReportBuilder.reportUserSearch(searchQuery, items)`

**Parameters**: 

searchQuery 
Type: String 
A string indicate the search query 

Items 
Type: number 
A number indicate the total number of items for this search 

**Example**: `EventReportBuilder.reportUserSearch(‘fun’, 214)`

### Report an Error Event 

**Description**: Fire the event when error is caught. 

**Syntax**: `EventReportBuilder.reportError(uuid, offendingURL, errorCode)` 

**Parameters**: 

Uuid 
Type: string 
A number indicate the tracking id obtained from Fabric 

offendingURL 
Type: String 
A string indicate the offending URL 

errorCode 
Type: number
A number indicate the error status code 

**Example**: `EventReportBuilder.reportAdState (‘adStart’, 0, 4650000, 1867)`

