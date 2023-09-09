## Coding Standard:
   ### I. Class/Interface Names:
          A. Interfaces start with I and first letter of word is capital letters and each word is a noun eg. IAPIResultHandler.
          B. Class name words must be composed of nouns and each letter starts with capital e.g. AccountFragment
             1. Master classes for model start with M_ e.g. M_Expense
             2. Transaction classes for model start with T_ e.g. T_DailyExpense
             3. View model classes name are composed of noun words ending with VM e.g. InputTextVM
          C. Business Logic classes ends with BLogic e.g. ExpenseComputationBLogic

    ### II. Class Attributes and Methods Ordering:
          A.   //Private Variables Area
          B.   //Protected Variables Area
          C.   //Public Variables Area
          D.   //Constructor or Singleton Method's Area
          E.   //Android Activity/Fragment Life Cycle Method's Area
          F.   //Initialization and Screen Display Initialization Area
          G.   //Validations Area
          H.   //CRUD Method Area
          I.   //Supplement methods to CRUD
          J.   //Inner Classes & Enums Area