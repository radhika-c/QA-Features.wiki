Feature 1:  
#### Trimming of URL spaces in story API:  
 
- [x]  Text story: Verify whether user will be able to save and publish a story with reference URL with spaces.And spaces are trimmed.  
- [x]  Verify whether API reference URL is also trimmed.  
- [x]  Verify whether user will be able to save and publish a story with Vidible URL with spaces.And spaces are trimmed.  
- [x]  Verify whether user will be able to save and publish a story with Social media URL with spaces.And spaces are trimmed.  
- [x]  Verify whether API Social media URL is also trimmed.    	
- [x]  Verify whether API Social media URL is also trimmed.    
- [x]  Verify whether user will be able to save and publish a story with Js Embeds with spaces.And apaces are trimmed.  
- [x]  Verify whether API JS Embeds is also trimmed	
- [x]  Video story:	Verify whether Verify whether user will be able to save and publish a story with 
- [x]  Video URL with spaces.And spaces are trimmed.	
- [x]  External story:Verify whether user will be able to save and publish a story with reference URL with spaces.And spaces are trimmed.    	
 
Feature 2: 
#### False Error on publish: 
- [x]  1.create story and save it and try to leave the story false error should not appear.
- [x]  2.create story and dono't save a story,error should appear.  

Feature 3: 
#### Scenarios for FB video element url:  
- [x]  1.Verify for the post with photo and text.
- [x]  2.Verify for post with lot of text.
- [x]  3.Verify for post with video and text.
- [x]  4.Verify for post with live video.
- [x]  5.Verify for post with photo,Video.     
Feature 4:
#### Add Menu Group:  
- [x]  1.Verify when adding menu group it gets added in list.
- [x]  2.Verify whether user is able to select from list.
- [x]  3.Verify the menu’s under ‘default’ menu group are only seen in amp version.
- [x]  4.Verify whether the menu group name given under any menu gets updated in api’s.
- [x]  5.Verify only when u assign menu group name to one of the menu then only u will be able to select the same to other menus.    
Feature 5:
#### Non Blocking Auto Save:  
- [x]  Verify whether the newly added element gets saved once the auto save is triggered.
- [x]  Verify whether the deleted element gets removed once the auto  save is triggered.
- [x]  Verify whether the modified version of the elements are seen after auto save is triggered in both existing and newly created story.
- [x]  Verify adding a new image to the story and cross check whether it is present after the auto save is triggered.
- [x]  Verify whether changing the caption and attribution of the image stay the same after the auto save
- [x]  Verify whether the URL added to the socialmedia element gets saved everytime after the auto save
- [x]  Verify whether the modified URL added and modified is available after the auto save
- [x]  Verify whether the Js embed added gets saved after the auto save.
- [x]  Verify whether the entities added to the story is getting saved after the auto saveis triggered.
- [x]  Verify whether the modified entities details gets saved after the auto save is triggered.
- [x]  Verify whether the images added to the image gallery element gets saved after the auto save is triggered.
- [x]  Verify whether the images removed from the image gallery gets removed from the story after the auto save is triggered
- [x]  Verify whether the story contains the latest version with the changes when refreshed after the auto save.
- [x]  Verify whether the new card added is present after the auto save is triggered.
- [x]  Verify whether the removed card is no more present after the auto save
- [x]  Verify whether the changes made to the card is updated after the auto save
- [x]  Verify whether the card ordered changed  is updated in the story after the autosave triggered.
- [x]  Verify whether the card share details are updated after the auto save is triggered.
- [x]  Verify whether the card share details are updated after the auto save is triggered.
- [x]  Verify whether the card share when switched off stays the same when the auto save is triggered.
- [x]  Verify whether the Headline that is modified gets saved right after the auto save is triggered.
- [x]  Verify whether the social share message that is modified gets saved right after the auto save is triggered.
- [x]  Verify whether changing tabs in the story does not affect teh auto save functionality.
- [x]  Verify whether the comments added to the elements gets saved when the auto savegets triggered.
jumping issue on auto save
- [x]  When we add text and summary elements for two times then add any other element. Elements are hiding.
- [x]  Verify Auto save functionality on different states of stories.
- [x]  Verify functionality of Auto save by Toggle On/Off of "Story Error messages"
- [x]  Verify functionality of Auto save for card sharing
- [x]  Verify functionality of Auto save for Multi user editing the same story.
- [x]  Move elements between cards auto save happens go to workspace and come back to the same story the moved elements change not seen.
- [ ]  Add some text and select draft js element after auto save the tool tip should get disappear.(but it appears)
- [x]  Irrespective the form is changed or not, Auto save call is triggered(Happens only in Social notificaion tab)
- [x]  Auto save for live blog story type not working.       
Feature 6:
#### Sitemap image URL's to be configurable:
- [x]  Config API Url's should be updated as per image repository.
- [x]  Sitemap also should be updated according to image repository.  
Feature 7:
#### Send published story JSON to WRU:
- [x]  1. Tested All Story Types except "Story Listicle" by directly publishing stories.
- [x]  2. Tested All Story Types except "Story Listicle" by setting schedule time to publish stories.
- [x]  3. Tested All Story Types except "Story Listicle" by rejecting & publishing the same stories.
- [x]  4. Tested All Story Types except "Story Listicle" by redraft & publishing a stories.
- [x]  5. Tested the "Story Recommended "Feature" toggle. 
- [x]  6. Create aBlank story with all elements & check WRU call is happening.
- [x]  7. Change the WRU Merchant key in editor & check its reflecting in WRU's URL.

Issues:

- [ ]  1. If we keep "WRU Merchant key" field is empty on Admin -> Settings -> Other page in Itsman then by default it should take default value in url as 100000. But its not taking default value.
- [ ]  2. If we deliberately fail a call to WRU API, then in itsman logs it should show message as "Could not send the story to WRU".


