# IMPLEMENTING-FUNCTIONS
def get_details():
name = input(&quot;Name: &quot;)
emp_id = input(&quot;ID: &quot;)
dept = input(&quot;Department: &quot;)
basic = float(input(&quot;Basic Salary: &quot;))
return name, emp_id, dept, basic
def calculate_salary(basic):
hra = basic * 0.20
da = basic * 0.10
pf = basic * 0.12
gross = basic + hra + da
net = gross - pf
return hra, da, pf, gross, net
def print_slip(name, emp_id, dept, basic, gross, net):
print(&quot;\n--- Salary Slip ---&quot;)

print(&quot;Name:&quot;, name)
print(&quot;ID:&quot;, emp_id)
print(&quot;Department:&quot;, dept)
print(&quot;Basic:&quot;, basic)
print(&quot;Gross:&quot;, gross)
print(&quot;Net:&quot;, net)
name, emp_id, dept, basic = get_details()
hra, da, pf, gross, net = calculate_salary(basic)
print_slip(name, emp_id, dept, basic, gross, net)
Output:
Name: Anita
ID: 102
Department: HR
Basic Salary: 50000
--- Salary Slip ---
Name: Anita
ID: 102
Department: HR
Basic: 50000.0
Gross: 65000.0
Net: 58400.0
