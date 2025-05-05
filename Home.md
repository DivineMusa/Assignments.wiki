A. (10 pts) Write a brief functional description for the function.
The function returns the average of the array. The input k is used incase you only want the average of the first k numbers in the list.

B. (10 pts) Generate functional test case based on functional description.
        //Functional TestCases	
	@Test
	public void functionalTest() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(3,average);
		assertEquals(2,output_f);
		
	}
C. (10 pts) Identify and specify the partitions and generate partition test cases.
		//Partition Test Cases
	//When K > list length
	@Test
	public void kGreater() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(10,average);
		assertEquals(3,output_f);	
	}
		
	//When K = list length
	@Test
	public void kEqual() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(5,average);
		assertEquals(3,output_f);
	}
		
	//When K < list length
	@Test
	public void kLess() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(3,average);
		assertEquals(2,output_f);
	}
		
	//test when K is equal to 0
	@Test
	public void kEqual0() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(0,average);
		assertEquals(0,output_f);	
	}
	
	//Test when list is empty
	@Test
	public void smallList() {
		int average[]= {1};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(average.length,average);
		assertEquals(1,output_f);
	}	
		
	//Test when negative elements in list
	@Test
	public void negativeList() {
		int average[]= {-5,-4,-3,-2,-1};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(5,average);
		assertEquals(-3,output_f);
	}
	//Test when negative elements in list
		@Test
		public void idk() {
			int average[]= {-5,-4,-3,-2,-1};
			UnitTesting obj1=new UnitTesting();
			int output_f=obj1.average(5,average);
			assertEquals(-3,output_f);
		}

	//Test when list is empty
	@Test
	public void emptyList() {
		int average[]= {};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(3,average);
		assertEquals(0,output_f);
	}
		
	//Test when list is empty
	@Test
	public void bothMinInpputs() {
		int average[]= {};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(0,average);
		assertEquals(0,output_f);
	}
D. (10 pts) Generate boundary value test cases.
//Boundary PARITIONS
	//Test the lower bound
	@Test
	public void kBelowLowerBound() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(-1,average);
		assertEquals(0,output_f);
	}
	
	//Test lower bound
	@Test
	public void kLowerBound() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(0,average);
		assertEquals(0,output_f);
	}

	
	//Test High bound
	@Test
	public void kUpperbound() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(5,average);
		assertEquals(3,output_f);
		}
	
	//Test above High bound
	@Test
	public void kAboveUpper() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(6,average);
		assertEquals(3,output_f);
		}
	
	@Test
	public void oneElement() {
		int average[]= {1};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(1,average);
		assertEquals(1,output_f);
		}
	
	//Test when K is negative
	@Test
	public void negativeK() {
		int average[]= {1,2,3,4,5};
		UnitTesting obj1=new UnitTesting();
		int output_f=obj1.average(-2,average);
		assertEquals(0,output_f);
	}
E. (10 pts) Implement the average function in a class Average and generate test cases using Junit. (Please also submit this part of the assignment in your individual GitHub classroom code)
I injected a Failures by putting an error in the for loop. I changed the i=0 to i=1.
<img width="959" alt="image" src="https://github.com/user-attachments/assets/cdf5d7cc-fee0-449c-bb96-4139694f523c" />

As you can see all the tests failed because if i=0 the first element of the array is never taken into account when calculating the average. This would make each expected value to be false. Lets fix this error.
<img width="958" alt="image" src="https://github.com/user-attachments/assets/b97ba5e2-c970-4ca2-ad5d-49badae7db14" />
0 Failures.

G. (25 pts) Measure the code coverage using a code coverage tools such as EclEmma. Your test case must achieve 100% branch coverage.
<img width="560" alt="image" src="https://github.com/user-attachments/assets/49eb67a0-40ac-4df9-b164-a229ef7c346a" />
