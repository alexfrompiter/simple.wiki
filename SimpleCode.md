## SimpleCode

tree structure (json format)

## Types:

### Simple types:
 int 
 float
 string
 buffer // byte array 
 date
 bool

Functions:
 all arguments have name

 func max(first: int, second: int) 
     if first >= second 
        return first
     else
        return second

 json format:
 func: {
    name: max,
    args: {
      first: int,
      second: int
    }
    code: [
      if: {
         condition: first >= second,
         then: [
            return first
         ]
         else: [  //optional
            return second
         ]
      }
    ]
 }

 func max(numbers: int[])
     if(numbers.length == 0)
        return undefined
     ret = numbers[0]
     for (number in numbers) 
         if number > ret
             ret = number
     return ret
       

Completed types:

 type User {

    public:
        name: string,
        surname: string?, // can be undefined
        birthday: date,
        male = true
        
        func fullName()
           return name + ' ' + surname
    private:
       _age: number
    static:
      




 }

Containers:
 array: example int[], string[]
 dir:   example float[string], string[int]

support undefined: 



