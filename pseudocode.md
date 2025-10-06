START
SET random_number = 1 to 100
PRINT "Guess my number(from 1 to 100)”
GET user_chosen_number 
WHILE user_chosen_number != random_number DO
      IF user_chosen_number > random_number THEN
        PRINT "Их байна"
        PRINT "Guess my number(from 1 to 100)”
        GET user_chosen_number
      ELSE
        PRINT "Бага байна."
		PRINT "Guess my number(from 1 to 100)”
       	GET user_chosen_number
      ENDIF
ENDWHILE
PRINT "Success!"
END
