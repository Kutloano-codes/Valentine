package com.mycompany.valentine;

import javax.swing.JOptionPane;

public class Valentine {

    public static void main(String[] args) {

        String name = JOptionPane.showInputDialog("Hey please enter your name");
        JOptionPane.showMessageDialog(null, "Hi " + name + ", happy Valentine's Day 💖");

        int answer = JOptionPane.showConfirmDialog(
                null,
                "Got anything planned?",
                "Valentine Check",
                JOptionPane.YES_NO_OPTION
        );

        if (answer == JOptionPane.YES_OPTION) {
            JOptionPane.showMessageDialog(null,
                    "Wow congratulations  that’s equivalent to owning a unicorn 🦄");
        } else {
            JOptionPane.showMessageDialog(null,
                    "Oh SAME! But all of me loves all of you, and that’s what matters 🙂");
        }
    }
}
