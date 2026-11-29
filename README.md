# IT-106-project2

import javax.swing.JOptionPane;

public class RideShareIPO {
    public static void main(String[] args) {
        String[] drivers = {"Driver 1", "Driver 2", "Driver 3"};
        int[] seats = {3, 2, 0};
        int[] passengers = {0, 1, 3};
        String[] music = {"Pop", "Hip-Hop", "R&B"};

        // Input
        String pickup = (String) JOptionPane.showInputDialog(null,
                "Select pickup location:", "Pickup", JOptionPane.QUESTION_MESSAGE,
                null, new String[]{"Current Location"}, "Current Location");
        if (pickup == null) return;

        String destination = "Fairfax";
        String preference = JOptionPane.showInputDialog("Enter your music preference:");
        if (preference == null) return;

        String available = "Available drivers:\n";
        for (int i = 0; i < drivers.length; i++) {
            if (seats[i] > 0) {
                available = available + (i + 1) + ". " + drivers[i]
                        + " - " + seats[i] + " seats - " + music[i] + "\n";
            }
        }

        String choice = JOptionPane.showInputDialog(available + "Enter driver number:");
        if (choice == null) return;
        String parking = JOptionPane.showInputDialog("Enter total parking cost:");
        if (parking == null) return;

        // Process
        int selected;
        double cost;
        try {
            selected = Integer.parseInt(choice) - 1;
            cost = Double.parseDouble(parking);
        } catch (NumberFormatException e) {
            JOptionPane.showMessageDialog(null, "Please enter a valid number.");
            return;
        }

        if (selected < 0 || selected >= drivers.length) {
            JOptionPane.showMessageDialog(null, "Invalid driver.");
            return;
        }
        if (seats[selected] == 0 || cost < 0 || !Double.isFinite(cost)) {
            JOptionPane.showMessageDialog(null, "No available seat or invalid cost.");
            return;
        }

        passengers[selected] = passengers[selected] + 1;
        seats[selected] = seats[selected] - 1;
        int people = passengers[selected] + 1;
        double costPerPerson = cost / people;

        // Output
        JOptionPane.showMessageDialog(null, "Ride confirmed!"
                + "\nDriver: " + drivers[selected]
                + "\nPickup: " + pickup
                + "\nDestination: " + destination
                + "\nMusic preference: " + preference
                + "\nDriver's music: " + music[selected]
                + "\nRemaining seats: " + seats[selected]
                + "\nParking per person: $" + String.format("%.2f", costPerPerson));
    }
}
