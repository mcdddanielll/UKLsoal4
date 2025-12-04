# UKLsoal4[Ukl44.java](https://github.com/user-attachments/files/23922791/Ukl44.java)
/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.ukl44;

import java.util.*;

public class Ukl44 {
    public static void main(String[] args) {
       
        int[] array = {1, 2, 3, 4, 2, 5};
        
        System.out.print("Array: {");
        for (int i = 0; i < array.length; i++) {
            System.out.print(array[i]);
            if (i < array.length - 1) System.out.print(", ");
        }
        System.out.println("}");
        
        
        Set<Integer> seen = new HashSet<>();
        Set<Integer> duplicates = new HashSet<>();
        
        
        for (int num : array) {
            if (!seen.add(num)) { 
                duplicates.add(num);
            }
        }
        
      
        if (!duplicates.isEmpty()) {
            System.out.print("Array memiliki elemen duplikat: ");
            
            List<Integer> dupList = new ArrayList<>(duplicates);
            for (int i = 0; i < dupList.size(); i++) {
                System.out.print(dupList.get(i));
                if (i < dupList.size() - 1) System.out.print(", ");
            }
            System.out.println();
        } else {
            System.out.println("Tidak ada elemen duplikat.");
        }
    }
}
     
    
