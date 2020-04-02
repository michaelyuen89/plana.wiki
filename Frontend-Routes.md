
Our components are organized as follows:

* Root
  * App
  * SideBar
  * (main component)


The following routes, defined in App, will render the following components:
* /
  * Splash

* /login
  * SessionForm

* /signup
  * SessionForm

* /home
  * SideBarContainer
  * MainContent
    * TaskDueIndex
      * TaskDueIndexItem
    * ProjectIndex
      * ProjectIndexItem

* /projects/:id
  * SideBarContainer
  * MainContent
    * TaskIndex
      * TaskIndexItem

* /projects/:id/tasks/:id
  * SideBarContainer
  * MainContent
    * TaskIndex
      * TaskIndexItem
    * TaskShow

* /teams/:id
  * SideBarContainer
  * MainContent
    * TeamShow