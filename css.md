/*
  Name: Group 9 Website
  By: Loay Qannan
  Email: engloayqannan@hotmail.com
  Date: 27/6/2021
  Main-Color: #fff568
 */

/* Start General Css */
* {
  box-sizing: border-box;
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: jf-regular;
}


.clear {
  clear: both
}

a {
  text-decoration: none;
}
.container {
  width: 80%;
  margin: auto;
}

.btn-website {
  background: #fff568;
  color: #505050;
  padding: 12px 60px;
  font-size: 26px;
  border-radius: 50px;
  display: inline-block;
  font-family: jf-bold;
}

.title-sec {
  margin-bottom: 30px;
  text-align: center;
}

.title-sec h3 {
  color: #505050;
  font-size: 23px;
  font-family: jf-bold;
}

.title-sec p {
  color: #59c6bc;
  font-size: 17px;

}

@font-face {
    font-family: jf-light;
    src: url("../fonts/jf-light.ttf") format("opentype");
}

@font-face {
    font-family: jf-regular;
    src: url("../fonts/jf-regular.ttf") format("opentype");
}


@font-face {
    font-family: jf-bold;
    src: url("../fonts/jf-bold.ttf") format("opentype");
}

@font-face {
    font-family: ge-tv;
    src: url("../fonts/ge-tv.ttf") format("opentype");
}


/* End General Css */

/* Start Navbar Css */
.navbar-sec {
  background-color: #59c6bc;
  padding: 30px 0;
}

.navbar-sec .logo {
  float: right;
  color: #FFF;
  font-family: jf-bold;
  font-size: 24px;
}

.navbar-sec .logo span {
  color: #fff568;
}

.navbar-sec nav {
  float: left;
}

.navbar-sec nav ul {
  list-style-type: none;
}

.navbar-sec nav ul li {
  display: inline-block;
  margin-left: 20px;
}

.navbar-sec nav ul li.active {
  background-color: #fff568;
  padding: 12px 30px;
  border-radius: 50px;
}

.navbar-sec nav ul li.active a {
  color: #505050;
}

.navbar-sec nav ul li:last-child {
  margin-left: 0;
}

.navbar-sec nav ul li a {
  color: #FFF;
}
/* End Navbar Css */
/* Start Welcome Css */
.welcome-sec {
  height: 820px;
  background-size: cover !important;
  position: relative;
}

.welcome-sec .overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0,0,0,0.4);
  padding: 150px 0;
}

.welcome-sec .content h1 {
  color: #FFF;
  font-size: 55px;
  font-family: ge-tv;
  margin-bottom: 30px;
}

.welcome-sec .content p {
  color: #FFF;
  font-size: 23px;
  line-height: 40px;
  margin-bottom: 30px;
}

@media (min-width: 1199px) {
  .welcome-sec .content p {
    width: 450px;
  }
}
/* End Welcome Css */
/* Start Services Css */
.services-sec {
  background-color: #FFF;
  padding: 80px 0
}

.services-sec .boxes {
  display: flex;
  justify-content: center;
  align-items: center;
}

@media (max-width: 1199px) {
  .services-sec .boxes {
    flex-direction: column;
  }
}

.services-sec .boxes .box {
  flex: 1;
  text-align: center;
  padding: 80px 30px;
  transition: all 0.3s linear
}

.services-sec .boxes .box:hover {
  transform: scale(1.03);
}

.services-sec .boxes .box:first-child {
  background-color:#2d98a2
}
.services-sec .boxes .box:nth-child(2) {
  background-color:#4fc5ba
}
.services-sec .boxes .box:nth-child(3) {
  background-color:#eb774c
}
.services-sec .boxes .box:last-child {
  background-color:#edbf47
}

.services-sec .boxes .box img {
  width: 76px;
  height: 78px;
  display: inline-block;
  margin-bottom: 20px;
}

.services-sec .boxes .box h3 {
  color: #FFF;
  margin-bottom: 20px;
}

.services-sec .boxes .box p {
  color: #FFF;
  line-height: 30px;
}
/* End Services Css */

/* Start Last Nes Css */
.lastNews-sec {
  background-color: #fafafa;
  padding: 80px 0;
}

.lastNews-sec .boxes {
  display: flex;
  justify-content: center;
  align-items: center;
}

@media (max-width: 1199px) {
  .lastNews-sec .boxes {
    flex-direction: column;
  }

  .lastNews-sec .boxes .box {
    margin: 0 !important;
    margin-bottom: 20px !important;
  }
}

.lastNews-sec .boxes .box {
  flex: 1;
  margin-left: 20px;
  transition: all 0.3s linear;
  position: relative;
}

.lastNews-sec .boxes .box .custom-span {
  position: absolute;
  left: 10px;
  top: 10px;
  background-color: rgba(255, 245, 104,0.7);
  border-radius: 5px;
  padding: 6px 10px;
  color: #262626
}

.lastNews-sec .boxes .box:hover {
  box-shadow: 0 0 15px 5px rgba(0,0,0,0.1);
  transform: scale(1.02);
}

.lastNews-sec .boxes .box:last-child {
  margin-left: 0;
}

.lastNews-sec .boxes .box img {
  width: 100%;
}

.lastNews-sec .boxes .box .content {
  background-color: #FFF;
  padding: 20px;
}

.lastNews-sec .boxes .box .content h4 {
    color: #737373;
    font-size: 14px;
    margin-bottom: 10px;
}

.lastNews-sec .boxes .box .content h4 i {
  padding-left: 5px;
  color: #4fc5ba;
  font-size: 18px;
}

.lastNews-sec .boxes .box .content h2 {
  color: #767676;
  font-size: 21px;
  font-family: jf-bold;
  margin-bottom: 10px;
}
.lastNews-sec .boxes .box .content p {
  color: #999;
  font-size: 16px;
  margin-bottom: 10px;
}

.lastNews-sec .boxes .box .content a {
  font-size: 18px;
}

/* End Last Nes Css */
/* Start Goals Css */
.goals-sec {
  background-size: cover !important;
  min-height: 380px;
  position: relative;
}

.goals-sec .overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(79, 197, 186,0.75);
  padding: 80px 0;
}

.goals-sec .title-sec h3,
.goals-sec .title-sec p {
  color: #FFF !important;
}

.goals-sec .boxes {
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.goals-sec .boxes .box {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}

.goals-sec .boxes .box img {
  display: inline-block;
  margin-left: 15px;
}

.goals-sec .boxes .box h4 {
  font-size: 35px;
  color: #FFF;
}

.goals-sec .boxes .box p {
  font-size: 22px;
  color: #505050;
}
/* End Goals Css */
