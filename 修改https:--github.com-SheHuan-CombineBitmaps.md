在https://github.com/SheHuan/CombineBitmap的基础上添加新的功能。
## 使用方式进行了封装
# How to
   To get a Git project into your build:
### Step 1. Add the JitPack repository to your build file
gradle
maven
sbt
leiningen
Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
### Step 2. Add the dependency

	dependencies {
	        implementation 'com.github.Simonhy:libary:1.1'
	}

