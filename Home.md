
class Payroll {
    public static void main(String[] args) {

        double basicSalary = 20000;
        double hra = 5000;
        double da = 3000;
        double tax = 1000;

        double grossSalary = basicSalary + hra + da;
        double netSalary = grossSalary - tax;

        System.out.println("Gross Salary: " + grossSalary);
        System.out.println("Net Salary: " + netSalary);
    }
}
