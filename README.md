# bday_card_bae
// just copy paste this code in Bluj and compile 



import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;


public class paklu extends JPanel implements ActionListener, MouseListener {

    // rewrite ur name 
    private String recipient = "Aviraj";
    private String message = "Wishing you a day filled with joy, laughter and cake and me !";
    private String sender = "From momo";

    
    private boolean opened = false;
    private final Timer timer;
    private final Random random = new Random();
    private final List<Confetti> confetti = new ArrayList<>();
    private int tick = 0;

    private static final Color[] COLORS = {
        new Color(0xE91E63), new Color(0xFFC107), new Color(0xFFFAA0),
        //something yellowish ..... idk what color and pastel ah yellow
        new Color(0x800000), new Color(0xFF0000), new Color(0xFF5722)
    };
    //   maroony ,  georgian wine red ah color  ,  orange 
private static class Confetti {
        double x, y, speed, drift;
        int size;
        Color color;
    }

    public paklu() {
        setPreferredSize(new Dimension(600, 450));
        setBackground(new Color(0xFFF8E1));
        addMouseListener(this);
        timer = new Timer(30, this);
        timer.start();
    }
    @Override
    public void actionPerformed(ActionEvent e) {
        tick++;
        if (opened) {
            if (confetti.size() < 120 && tick % 2 == 0) {
                Confetti c = new Confetti();
                c.x = random.nextInt(Math.max(1, getWidth()));
                c.y = -10;
                c.speed = 2 + random.nextDouble() * 3;
                c.drift = random.nextDouble() * 2 - 1;
                c.size = 6 + random.nextInt(8);
                c.color = COLORS[random.nextInt(COLORS.length)];
                confetti.add(c);
            }
            for (Confetti c : confetti) {
                c.y += c.speed;
                c.x += c.drift;
                if (c.y > getHeight()) {
                    c.y = -10;
                    c.x = random.nextInt(Math.max(1, getWidth()));
                }
            }
        }
        repaint();
    }

    
    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2 = (Graphics2D) g;
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g2.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        if (opened) {
            drawInside(g2);
        } else {
            drawFront(g2);
        }
    }

    private void drawFront(Graphics2D g2) {
        int w = getWidth();
        int h = getHeight();

        
        g2.setPaint(new GradientPaint(0, 0, new Color(0xFF80AB), 0, h, new Color(0xFFD180)));
        g2.fillRoundRect(30, 30, w - 60, h - 60, 30, 30);
        g2.setColor(Color.WHITE);
        g2.setStroke(new BasicStroke(4));
        g2.drawRoundRect(30, 30, w - 60, h - 60, 30, 30);
        g2.setColor(Color.WHITE);
        g2.setFont(new Font("SansSerif", Font.BOLD, 44));
        drawCentered(g2, "Happy Birthday!", w / 2, 120);

        
        int bounce = (int) (Math.sin(tick / 10.0) * 8);
        drawBalloon(g2, w / 2 - 110, 190 + bounce, COLORS[0]);
        drawBalloon(g2, w / 2, 170 - bounce, COLORS[2]);
        drawBalloon(g2, w / 2 + 110, 190 + bounce, COLORS[1]);

        g2.setColor(Color.WHITE);
        g2.setFont(new Font("SansSerif", Font.ITALIC, 18));
        drawCentered(g2, "Click to open", w / 2, h - 60);
    }

    private void drawBalloon(Graphics2D g2, int cx, int cy, Color color) {
        
        g2.setColor(new Color(255, 255, 255, 200));
        g2.setStroke(new BasicStroke(2));
        g2.drawLine(cx, cy + 50, cx, cy + 130);
         g2.setColor(color);
        g2.fillOval(cx - 35, cy - 45, 70, 95);
        
        g2.setColor(new Color(255, 255, 255, 120));
        g2.fillOval(cx - 20, cy - 30, 14, 22);
        
        g2.setColor(color.darker());
        int[] xs = {cx - 6, cx + 6, cx};
        int[] ys = {cy + 58, cy + 58, cy + 48};
        g2.fillPolygon(xs, ys, 3);
    }

    private void drawInside(Graphics2D g2) {
        int w = getWidth();
        int h = getHeight();
 g2.setColor(Color.WHITE);
        g2.fillRoundRect(30, 30, w - 60, h - 60, 30, 30);
        g2.setColor(new Color(0xE91E63));
        g2.setStroke(new BasicStroke(4));
        g2.drawRoundRect(30, 30, w - 60, h - 60, 30, 30);

        
        g2.setColor(new Color(0xC2185B));
        g2.setFont(new Font("SansSerif", Font.BOLD, 34));
        drawCentered(g2, "Dear " + recipient + ",", w / 2, 110);

        
        g2.setColor(new Color(0x424242));
        g2.setFont(new Font("SansSerif", Font.PLAIN, 22));
        drawWrapped(g2, message, w / 2, 170, w - 140);

       
        drawCake(g2, w / 2, h - 130);
        g2.setColor(new Color(0x757575));
        g2.setFont(new Font("SansSerif", Font.ITALIC, 18));
        drawCentered(g2, sender, w / 2, h - 50);

        
        for (Confetti c : confetti) {
            g2.setColor(c.color);
            g2.fillRect((int) c.x, (int) c.y, c.size, c.size);
        }
    }

    private void drawCake(Graphics2D g2, int cx, int baseY) {
        
        g2.setColor(new Color(0x8D6E63));
        g2.fillRoundRect(cx - 70, baseY, 140, 45, 12, 12);
        g2.setColor(new Color(0xF48FB1));
        g2.fillRoundRect(cx - 50, baseY - 30,100, 35, 12, 12);
        // fuck ass code for icing drips
        g2.setColor(Color.WHITE);
        for (int i = -40; i <= 40; i += 20) {
            g2.fillOval(cx + i - 8, baseY - 8,16,16);
        }
        
        g2.setColor(new Color(0xFDE68A));
        g2.fillRect(cx - 4, baseY - 60, 8, 30);
        
        int flicker = (int) (Math.sin(tick / 2.0) * 3);
        g2.setColor(new Color(0xFFC107));
        g2.fillOval(cx - 6 - flicker / 2, baseY - 82, 12 + flicker, 22);
        g2.setColor(new Color(0xFF5722));
        g2.fillOval(cx - 3, baseY - 74, 6, 12);
    }


    private void drawCentered(Graphics2D g2, String text, int cx, int y) {
        FontMetrics fm = g2.getFontMetrics();
        g2.drawString(text, cx - fm.stringWidth(text) / 2, y);
    }

    private void drawWrapped(Graphics2D g2, String text, int cx, int y, int maxWidth) {
        FontMetrics fm = g2.getFontMetrics();
        String[] words = text.split(" ");
        StringBuilder line = new StringBuilder();
        for (String word : words) {
            String test = line.length() == 0 ? word : line + " " + word;
            if (fm.stringWidth(test) > maxWidth && line.length() > 0) {
                drawCentered(g2, line.toString(), cx, y);
                y += fm.getHeight();
                line = new StringBuilder(word);
            } else {
                line = new StringBuilder(test);
            }
        }
        drawCentered(g2, line.toString(), cx, y);
    }

    
    @Override
    public void mouseClicked(MouseEvent e) {
        opened = !opened;
        if (!opened){
            confetti.clear();
        }
    }
    @Override public void mousePressed(MouseEvent e) { }
    @Override public void mouseReleased(MouseEvent e) { }
    @Override public void mouseEntered(MouseEvent e) { }
    @Override public void mouseExited(MouseEvent e) { }

    // ----- Edit message dialog -----
    private void editMessage() {
        JTextField nameField = new JTextField(recipient);
        JTextField msgField = new JTextField(message);
        JTextField fromField = new JTextField(sender);
        Object[] fields = {
            "who do u want to send it to:", nameField,
            "type in ur Message:", msgField,
            "your name:", fromField
        };
        int result = JOptionPane.showConfirmDialog(
            this, fields, "click here to edit d card", JOptionPane.OK_CANCEL_OPTION);
        if (result == JOptionPane.OK_OPTION) {
         recipient = nameField.getText();
            message = msgField.getText();
            sender = fromField.getText();
        }
    }

    
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("surprise ur bf");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
             paklu card = new paklu();
            JButton editButton = new JButton("Change Message");
            editButton.addActionListener(e -> card.editMessage());

            frame.setLayout(new BorderLayout());
            frame.add(card, BorderLayout.CENTER);
            frame.add(editButton, BorderLayout.SOUTH);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
