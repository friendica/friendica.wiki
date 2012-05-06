Users
* [Is it possible to have different avatars per profile?](#q1)
* [What is the difference between blocked|ignored|archived|hidden contacts?](#q3)

Admins
* [Can I configure multiple domains with the same code instance?](#q2)

## <a id="q1" /> Is it possible to have different avatars per profile?

We had this originally, and it introduced privacy leakage - this was the same profile photo used in conversations with that person and people knew they weren't seeing the same profile that other people saw.
Have since decided that we can probably do this - but only use the default profile photo in posts - all posts.
Somebody will know they aren't seeing the default profile, but this isn't hard to figure out anyway. Anybody can access the default profile and compare to what they see from a sparkle link. 
Anyway, it's possible. It just needs somebody to roll up their sleeves and get it done.

## <a id="q2" />Can I configure multiple domains with the same code instance?
You can do that. What you can't do is point two different domains at the same database.
As long as .htconfig.php exists to keep it from trying to do an install, you can keep the real config in `include/$hostname/.htconfig.php`
All of the cache and lock stuff can be configured per instance.

## <a id="q3" />What is the difference between blocked|ignored|archived|hidden contacts?

We prevent direct communication with blocked contacts. They are not included in delivery, and their own posts to you are not imported; however their conversations with your friends will still be visible in your stream. If you remove a contact completely, they can send you another friend request. Blocked contacts cannot do this. They cannot communicate with you directly, only through friends.  

Ignored contacts are included in delivery - they will receive your posts. However we do not import their posts to you. Like blocking, you will still see this person's comments to posts made by your friends.

[A plugin called "blockem" can be installed to collapse/hide all posts from a particular person in your stream if you desire complete blocking of an individual, including his/her conversations with your other friends.]   

An archived contact means that communication is not possible and will not be attempted (perhaps the person moved to a new site and removed the old profile); however unlike blocking, existing posts this person made before being archived will be visible in your stream.

A hidden contact will not be displayed in any "friend list" (except to you). However a hidden contact will appear normally in conversations and this may expose his/her hidden status to anybody who can see the conversation.   