# interview-jan-30-2026



Optian A - Kotlin


Task 1 — Fix Production Bug ---

object LoginValidator{

    private const val USERNAME_CORRECT = "user" 
    private const val PASSWORD_CORRECT = "password"

  fun isValid(username: String, password: String): Boolean {

      val u = username.trim()
      val p = password.trim()

      if (u.isBlank() || p.isBlank()) return false

      return u == USERNAME_CORRECT && p ==  PASSWORD_CORRECT
      }

  }

-------------------------------------------------------------


Task 2 — Add Unit Tests


class LoginValidatorUnitTest {

      @Test
      fun 'valid credentials should return true'(){
            assertTrue(LoginValidator.isValid("user", "password"))
      }

      @Test
      fun 'invalid username in this case returns false'(){    
         assertFalse(LoginValidator.isValid("wrongUser", "password"))
         assertFalse(LoginValidator.isValid("u ser", "password")
      }

      @Test
      fun 'invalid password in this case returns false'(){    
         assertFalse(LoginValidator.isValid("user", "wrongpassword"))
         assertFalse(LoginValidator.isValid("user", "pass word")
      }

      @Test
      fun 'whitespace and blank handling'(){    
         assertTrue(LoginValidator.isValid("  user  ", "password")
         assertFalse(LoginValidator.isValid("", "password")
         assertFalse(LoginValidator.isValid("   ", "password")
         assertFalse(LoginValidator.isValid("user", "")
         assertFalse(LoginValidator.isValid("  user  ", "     ")
      }

}


------------------------------------------------------



Task 3 — Fix a Flaky UI Test (Explain + Code)



classLoginUiTest{

  @Before fun registerIdLingResource(){
    IdlingRegistry.getInstance().register(ExpressoIdlinResource.countingIdlingResource)
  }


  @After fun registerIdLingResource(){
    IdlingRegistry.getInstance().unregister(ExpressoIdlinResource.countingIdlingResource)
  }


        @Test fun invalidLoginShownsError() {
              onvView(withId(R.id.username)).perform(typeText("bad))
              onvView(withId(R.id.password)).perform(typeText("creds))
              onvView(withId(R.id.login)).perform((click()))



          // here Expresso will wait until the countingIdlingResource is idle
              onvView(withId(R.id.error)).check(matches(isDisplayed())) 
        }
}


Root Cause Explanation: IN this case expresso automatically waits for the Ui thread to be completed or by any sync mechanism 


-----------------------------------------------

Task 4 — Short Strategy Note (2–4 bullets)



Explain: 
● What you test at unit vs UI level.


Unit: pure business logic, View model, formatters, functions, parsers, mocked responses from api (network layers)
Ui Level: E2e login flows, happy path inserting correct username and password, unhappy paths with wrong username/password 

● How you avoid flaky tests.

Increase the level of tests deterministics , as for example, injection of dependency , use of network stubs. Refer to web elements directly by css Ids, use of implicit waits for element before interacting with it. Capture screenshot when error happens for future analisis. 






