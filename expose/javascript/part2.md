1.shows 3 because the for loop goes 0,1,2 and then goes to 3 and sees it has met the terminating condition but i is still technically 3 so 3 is printed.
2.150 prints because it is the last price before the loop ends so 300=price and multiply that by discount (1-0.5) and you get 150
3.also prints 150 because 150*100/100 is still 150
4.[50,100,150] returns an array of the discounted prices since the discount is 50% the array ar the beginning is the final return.
5.error because let is only there for the block scope so i is not defined outside and console.log will error
6.it would also error since it also uses let and only is defined in the scope of the for loop and console.log is outside it so it will cause an error
7.it will be 150 because the let's scope is the function block and console.log is within the block and it shows the last price which is 150 after the discount
8.it returns [50,100,150] because the let's are all declared correctly and the scope matches the returns and when the 50% discount applies and we get the array 50,100,150
9. error because let is only there for the block scope so i is not defined outside and console.log will error
10. shows 3 since length never changes the const never runs into an error and the correct length of 3 is shown
11. it returns [50,100,150] because const means you can't change the array but it doesn't mean values can't be added so all the values of 50,100,150 being pushed are valid and the return is valid.
12. A.alert(student.name) B.alert(student[Grad Year]) C.student.greeting() D.alert(student['Favorite Teacher'].name) E.alert(student.courseLoad[0])
13. A.32 B.1 C.3 D.3null E.4 F.0 G.3undefined H.NaN
14. A.true B.false C.true D.false E.true F.true
15. the == operator converts the typing and then compares if they are different types while === only will convert of same type and if they are different it returns false
17.[2,4,6] will be returned. The loop iterates through 1,2,3 and the callback function for each value doSomething doubles it and each result gets pushed to newArr which is returned.
19. 1, 4, 3, 2