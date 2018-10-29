# 1.	INTRODUCTION
## 1.1 	Version Control
## 1.2 	Overview
Graphical user interface features, the use case of Mega Reji is planned to be tested. Requirements and functions had been determined in SRS and SDD documents before.
## 1.3 	Scope
This document includes the test plan of the use cases, test design specifications and the test cases correspond to test plan.
## 1.4 	Terminology
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/terminology.png)
# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested. Mega Reji has three main part: Pre- Production Mode, Production Mode ande Post Production mode. In this section Graphical User Interface of Mega Reji and Mobile Application features will be discussed for testing.
## 2.1 	Graphical User Interface (GUI)
Graphical user interface contains login and register pages, user’s personal pages according to their roles in film production company. There are three main part of user interface: Pre- Production Mode, Production Mode and Post Production Mode. There are text fields, date fields, combo boxes, buttons and tables according to features of pages. Each user have to login the system, if user has not account, he/she have to register to the system. Then the account have to be confirmed by an authorized person. After confirmation operation, the user could login the system, then user is directed to him/her personal page. In personal pages, there are options according to user’s role in company.
##2.2 	Mobile Application (MA) 
Mobile Application is for all members of film production company. Users can create reports, they can see other reports which are created by other users, they can confirm reports, they can enter actor and actress information, etc in line with their roles in company.
# 3.	ITEM PASS/FAIL CRITERIA
## 3.1 	Exit Criteria
Describe under what conditions the testing of the product is considered successful.  Some examples are:
•	100% of the test cases are executed
•	95% of the test cases passed
•	All High and Medium Priority test cases passed
 
# 4.	REFERENCES
[1] 	CankayaUniversity, “CankayaUniversity/ceng-407-408-project-megareji,” GitHub. [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-project-megareji/wiki/SRS. [Accessed: 23-Oct-2018].
[2] 	CankayaUniversity, “CankayaUniversity/ceng-407-408-project-megareji,” GitHub. [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-project-megareji/wiki/SDD. [Accessed: 23-Oct-2018].
# 5.	TEST DESIGN SPECIFICATIONS
## 5.1 	Graphical User Interface (GUI)
### 5.1.1 Subfeatures to be tested
#### 5.1.1.1	Login Button (GUI.LOGIN.BTN)
Users have to enter their email addresses or user name and password in order to login the system by selecting login button.
#### 5.1.1.2	Register Button (GUI.REG.BTN)
If a user has not an account, he/she has to create an account, he/she has to enter his/her name, surname, email address and password in order to register the system by using register button. 
#### 5.1.1.3	Enter Actor/Actress Information Button (GUI.ENTER_ACT_INFO.BTN)
Production and director groups members can select enter actor/actress information button and enters actors or actress’ information.
#### 5.1.1.4	Save Actor/Actress Information Button (GUI.SAVE_ACT_INFO.BTN) 
Production and director groups members enter actor/ actress information and save information by selecting save actor/actress information button.

#### 5.1.1.5	Show All Request Reports Button (GUI.SHOW_ALL_REQ_REP.BTN)
Production and director groups members can select show all request reports button and they can see all request reports.

#### 5.1.1.6	Confirm Actor/Actress Button (GUI.CONFIRM_ACT.BTN)
Production and director group members confirm actor/actress by selecting confirm actor/actress button.

##### 5.1.1.7	Confirm Place Button (GUI.CONFIM_PLACE.BTN)
Production and director group members confirm the place where movie will be shooted by selecting confirm place button.
##### 5.1.1.8	Send Notification Button (GUI.SEND_NOT.BTN)
Director and stage group members can send notification to other members by using send notification button.

##### 5.1.1.9	Offer Place Button (GUI.OFFER_PLACE.BTN)
Scenarist and director groups members can offer place by selecting offer place button.

##### 5.1.1.10	Offer Actor/Actress Button (GUI.OFFER_ACT.BTN)
Scenarist and director groups members can offer actor/actress by selecting offer actor/actress button.

##### 5.1.1.11	Write Scenario Button (GUI.WRITE_SCN.BTN)
Scenarist select write scenario button and they are directed to writing scenario page.

#### 5.1.1.12	Create a Plan Button (GUI.CREATE_PLAN.BTN)
Director group members select create a plan button and they are directed to create plan page.

##### 5.1.1.13	Create Request Report Button (GUI.CREATE_REQ_REP.BTN)
Sound, Display, Light and Art groups members select create request button and he/she is directed to create request report page.

#### 5.1.1.14	Show Place Reports Button (GUI.SHOW_PLACE_REP.BTN)
Production and producer groups members select show place reports button and they are directed to place reports page.

#### 5.1.1.15	Create Post Production Report Button (GUI.CREATE_POST_PROD_REP.BTN)
Post production group members select create post production report button and they are directed to create post production report page.

### 5.1.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-project-megareji/blob/master/testC1.png)
![](https://github.com/CankayaUniversity/ceng-407-408-project-megareji/blob/master/testC2.png)
       
## 5.2 Mobile Application(MA)
### 5.2.1 Subfeatures to be Tested
#### 5.2.1.1 Control Email System (MA.CONT_EMAIL)
Controls whether email system works or not.

### 5.2.2 Test Cases
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/testc3.png)

# 6.Detailed Test Cases
## 6.1 GUI.LOGIN.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/gui_login.png)

## 6.2 	GUI.REG.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/gui_reg.png)

## 6.3 	GUI.ENTER_ACT_INFO.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/gui_act_info.png)

## 6.4 	GUI.SAVE_ACT_INFO.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/gui_save_act.png)

## 6.5 	GUI.SHOW_ALL_REQ_REP.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/gui_show_all_req_rep.png)

## 6.6 	GUI.CONFIRM_ACT.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/confirm_act.png)

## 6.7 	GUI.CONFIRM_PLACE.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/confirm_place.png)

## 6.8 	GUI.SEND_NOT.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/send_not.png)

## 6.9 	GUI.OFFER_PLACE.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/offer_place.png)

## 6.10 GUI.OFFER_ACT.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/offer_Act.png)

## 6.11 GUI.WRITE_SCN.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/write_scn.png)

## 6.12 GUI.CREATE_PLAN.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/create_plan.png)

## 6.13 GUI.CREATE_REQ_REP.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/create_req_rep.png)

## 6.14 GUI.SHOW_PLACE_REP.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/show_Place_Rep.png)

## 6.15 GUI.CREATE_POST_PROD_REP.BTN
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/create_post_prod_rep.png)

## 6.16 MA.EMAIL
![](https://github.com/arzukaya/ceng-407-408-project-megareji/blob/master/ekran_görüntüsü/MA_email.png)