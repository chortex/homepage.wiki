# Résumé
This document explains how HTML and CSS were used to create a web page with a résumé in it.

# ```<head>```
It includes ```<meta>``` and ```<link>``` tags that can be better understood by looking at the source code of [index.html](https://github.com/chortex/homepage/blob/develop/index.html).
# ```<body>```
Body consists of different parts of main content which are structured by ```<div>``` and ```<section>``` blocks. There are two sections of document both include different kinds of information and has different styles.
Left section ```class="experience section-padding"``` consists of general and contact info about the applicant. Also in the left section of a document there is an avatar which also has own id. In a right section called ```class="experience section-padding"``` there is an information block about work & education experience of applicant, technical skills and hobbies.
The code below describes the structure of main content in ```<body>```:
```
<body>
  <div class="resume-wrapper">
    <section class="profile section-padding">
      <div class="container">
        <div class="picture-resume-wrapper">
          <div class="picture-resume">
          <span><img src="" alt="" /></span> <!-- AVATAR OF APPLICANT  -->
        </div>
           <div class="clearfix"></div>
      </div>
        <div class="name-wrapper">
          <h1> <!-- NAME AND LAST NAME  --> </h1>
        </div>
        <div class="clearfix"></div>
        <div class="contact-info clearfix">
          <ul class="list-titles">
            <li></li>
            <li></li>
          </ul>
          <ul class="list-content ">
            <li> <!-- PHONE NUMBER  --> </li>
            <li> <!-- STATE AND COUNTRY  --> </li>
          </ul>
        </div>
        <div class="contact-presentation">
          <p> <!-- PRESENTATION RESUME  --> </p>
        </div>
        <div class="contact-social clearfix">
          <ul class="list-titles"> <!-- SOCIAL MEDIA  -->
            <li></li>
            <li></li>
            <li></li>
            <li></li>
            <li></li>
          </ul>
          <ul class="list-content"> <!-- REMEMBER TO PUT THE URL ON THE HREF TAG  -->
            <li></li>
            <li><a href=""></a></li> <!-- YOUR Facebook USER  -->
            <li><a href=""></a></li> <!-- YOUR EMAIL  -->
            <li><a href=""></a></li> <!-- YOUR linkdin USER  -->
            <li><a href=""></a></li> <!-- YOUR github USER  -->
          </ul>
        </div>
      </div>
    </section>
    
    <section class="experience section-padding">
      <div class="container">
        <h3 class="experience-title">Experience</h3>
        
        <div class="experience-wrapper">
          <div class="company-wrapper clearfix">
            <div class="experience-title"></div> <!-- NAME OF THE COMPANY YOUWORK WITH  -->
            <div class="time"></div> <!-- THE TIME YOU WORK WITH THE COMPANY  -->
          </div>
          
          <div class="job-wrapper clearfix">
            <div class="experience-title"> </div> <!-- JOB TITLE  -->
            <div class="company-description">
              <p></p>  <!-- JOB DESCRIPTION  -->
            </div>
          </div>
          
          <div class="company-wrapper clearfix">
            <div class="experience-title"></div> <!-- NAME OF THE COMPANY YOUWORK WITH  -->
            <div class="time"></div> <!-- THE TIME YOU WORK WITH THE COMPANY  -->
          </div>
          
           <div class="job-wrapper clearfix">
            <div class="experience-title"></div> <!-- JOB TITLE  -->
            <div class="company-description">
              <p></p>  <!-- JOB DESCRIPTION  -->
            </div>
            
          </div>
          <h3 class="experience-title">Education</h3>
          <div class="company-wrapper clearfix">
            <div class="experience-title"></div> <!-- NAME OF THE UNIVERSITY  -->
            <div class="time"></div> <!-- THE TIME YOU STUDIED  -->
          </div>
          
           <div class="job-wrapper clearfix">
            <div class="experience-title"> </div> <!-- TITLE  -->
            <div class="company-description">
              <p></p>   <!-- DESCRIPTION  -->
            </div>
          </div>
          
        </div><!--Skill experience-->
        
        <div class="section-wrapper clearfix">
          <h3 class="section-title">Skills</h3>  <!-- YOUR SET OF SKILLS  -->
            <ul>
              <li class="skill-percentage"></li>
              <li class="skill-percentage"></li>
              <li class="skill-percentage"></li>
              <li class="skill-percentage"></li>
              <li class="skill-percentage"></li>
              <li class="skill-percentage"></li>
              
            </ul>
          
        </div>
        
        <div class="section-wrapper clearfix">
          <h3 class="section-title">Hobbies</h3>  <!-- DESCRIPTION OF YOUR HOBBIES -->
          <p></p>
          <p></p>
        </div>
        
      </div>
    </section>
    
    <div class="clearfix"></div>
  </div>
</body>
```


