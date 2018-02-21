<html>
<head>
<title>   </title>
HTML- Формы
</head>
<body>
<form>
   <fieldset>
     <table>
        <tr> <td> User Name </td> <td> <input type="text" name"textname" value="" Placeholder="Name" </td>
        </tr>
        <tr>
    <td> Password </td>
    <td> <input type="password" name="pwd"/> </td>
<tr><td> Stream </td>
       <td> Art <input type="checkbox" name="name" value="Arts" />
     Science <input type="checkbox" name="name" value="Science" />
       </td>
</tr>
<tr>
    <td> Gender</td>
    <td> Male <input type="Radio" name="Gender"/>
     FeMale <input type="Radio" name="Gender"/>
     Transgender <input type="Radio" name="Gender"/> </td>
</tr>
<tr><td>Choose your favourite color</td><td><input type="color"/></td>
     
</tr>
<tr> 
    <td colspan="2">
	<input type="reset"  name="name" value="Reset"/> 
	<input type="submit" onclick="alert('Hello Shahnoz your data saved successfuly')" name="btnSubmit" value="Submit"/> </td>
</tr>
 </table> 
 </fieldset>
 
 <tr> 
 <td> Textarea</td>
 <br/>
 <textarea name="message" cols="20" rows="5">
 </textarea>
 <br/>
 <tr>
 <td> Select</td>
 <Select name="fdggffd">
 <option value="1"> Зал 1 </option>
 <option value="2"> Зал 2 </option>
 <option value="3"> Зал 3 </option>
 <option value="4"> Зал 4 </option>
 </select>
 </tr>
 
 </tr>
 </form>
 </body>