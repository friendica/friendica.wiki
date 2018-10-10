# A few real life examples

## 1. Images

`body matches "/\\[img/"` 

Pictures are nice and I'm fine to watch them only _on click_ to safe space in my stream and I described the pattern without the closing bracket, because some image tags come in a simple way ( `[img]` ) and others come in such a way `[img=480x640]`.


## 2. Reshares by specific contacts

`author_link matches "/<name>/" && body matches "/\\[share author=/"`

This rule combines two rules with the logical _"and"_ - this means that the second part will only be checked, after the first one became true. With author_link ( for example `author_link matches "/cat_alina/"` ) the rule checks for users with cat_alina string in 
profile-URL and if it happens, then the second part will check the item body for `[share author]`  which appears only in reshared items.


## 3.  _inoffiziell_ or _unofficial_

`author_name matches "/[ui]noffi(ziell|cial)/i" || body matches "/\\[share author=.*[ui]noffi(cial|ziell)/i"`

I want to filter all those news pages and luckily a lot of them contain the word inoffiziell or unofficial. So I search for `(inoffiziell|unofficial)` in author name **or** ( logical or ) for `(inoffiziell|unofficial)` as attribute in `[share author]` to ( as described above ) catch also reshared items. My regex `[ui]noffi(ziell|cial)` describes at least the same as `(inoffiziell|unofficial)` and the **i** after the second backslash tells the regex engine to check case **i**nsensitively for the pattern.


## 4. _not-equal_

`author_link != 'friendica.example.tld/profile/username && body matches "/blubb/"`

This rule matches items that have the word _blubb_ in their body and which were not published by the profile _friendica.example.tld/profile/username_