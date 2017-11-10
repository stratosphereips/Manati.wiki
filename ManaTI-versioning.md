##  [**major**].[**minor**].[**release**].[**build**]

**major**: Really a marketing decision. 

**minor**: Starts from 0 whenever major is incremented. +1 for every version that goes public.

**release**: Every time new version is built and released. Reset to 0 upon minor++ or major++.

**build**: taken from versioning tool.  git rev-list --count HEAD

Example: 0.8.0.537a
-------------------

0: We are still thinking that ManaTI can do more ... 😃

8: 8 minor thinks? well it is not like that

0: Because the first official OpenSource release start with 0 😋

537a: the revision number in git plus the letter *a*, it indicates **alpha** version