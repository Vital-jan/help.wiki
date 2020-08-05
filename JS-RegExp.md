    let regexp = /[^;:D)~-]/;
    console.log(!regexp.test(str)) - возв. true если в строке str присутствуют только символы из списка regexp в квадратных скобках после символа ^

    let regexp2 = /[;:]/;
    console.log(!regexp2.test(str)) - возв. true если в строке str присутствует хоть один символ из списка regexp2 в квадратных скобках