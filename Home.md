src/main/java/berlinclock

package berlinclock;

public class BerlinClock {
    private final YellowLamp yellowLamp;
    private final HourLamps hourLamps;
    private final MinuteLamps minuteLamps;

    private int seconds = -1;
    private int hours;
    private int minutes;

    public BerlinClock() {
        this.yellowLamp = new YellowLamp();
        this.hourLamps = new HourLamps(4, 4);
        this.minuteLamps = new MinuteLamps(11, 4);
    }

    public String getYellowLamp() {
        return yellowLamp.display(seconds);
    }

    public String displayHourLamps() {
        return hourLamps.display(hours);
    }

    public String displayMinuteLamps() {
        return minuteLamps.display(minutes);
    }

    public void setHours(int hours) {
        this.hours = hours;
    }

    public void setMinutes(int minutes) {
        this.minutes = minutes;
    }

    public void setSeconds(int seconds) {
        this.seconds = seconds;
    }
}



src/main/java/berlinclock/


public enum ClockStatus {
    YELLOW,
    RED, OFF
}

display
public class Display {
    private static final String SEPARATOR = " ";

    public static String display(List<ClockStatus> lamps) {
        StringBuffer presentation = new StringBuffer();
        for (ClockStatus status : lamps) {
            presentation.append(status);
            presentation.append(SEPARATOR);
        }
        return presentation.toString();
    }
}

HourLaps

package berlinclock;

import java.util.ArrayList;
import java.util.List;

import static berlinclock.ClockStatus.RED;

public class HourLamps {
    private List<ClockStatus> topLamps;
    private List<ClockStatus> bottomLamps;

    public HourLamps(int numberOfTopLamps, int numberOfBottomLamps) {
        this.topLamps = new ArrayList<>(numberOfTopLamps);
        this.bottomLamps = new ArrayList<>(numberOfBottomLamps);
    }

    public String display(int hours) {
        configureLampsToShow(hours);
        return display();
    }

    private String display() {
        StringBuffer lampDisplay = new StringBuffer();

        lampDisplay.append("top:\n");
        lampDisplay.append(Display.display(topLamps));

        lampDisplay.append("\nbottom:\n");
        lampDisplay.append(Display.display(bottomLamps));

        return lampDisplay.toString();
    }

    private void configureLampsToShow(int hours) {
        while (hours > 0) {
            if (multipleOfFive(hours)) {
                hours = configureTopRowOfLamps(hours);
                continue;
            }
            hours = configureBottomRowOfLamps(hours);
        }
    }

    private int configureBottomRowOfLamps(int hours) {
        bottomLamps.add(RED);
        hours = hours - 1;
        return hours;
    }

    private int configureTopRowOfLamps(int hours) {
        topLamps.add(RED);
        hours = hours - 5;
        return hours;
    }

    private boolean multipleOfFive(int hours) {
        return hours % 5 == 0;
    }
}

minuteL

package berlinclock;

import java.util.ArrayList;
import java.util.List;

import static berlinclock.ClockStatus.RED;
import static berlinclock.ClockStatus.YELLOW;
import static com.google.common.collect.Lists.reverse;

public class MinuteLamps {
    private final List<ClockStatus> topLamps;
    private final List<ClockStatus> bottomLamps;

    public MinuteLamps(int numberOfLampsInTopRow, int numberOfLampsInBottomRow) {
        this.topLamps = new ArrayList<>(numberOfLampsInTopRow);
        this.bottomLamps = new ArrayList<>(numberOfLampsInBottomRow);
    }

    public String display(int minutes) {
        configureLampsToShow(minutes);
        return display();
    }

    private String display() {
        StringBuffer lampDisplay = new StringBuffer();
        lampDisplay.append("top:\n");
        lampDisplay.append(Display.display(reverse(topLamps)));
        lampDisplay.append("\nbottom:\n");
        lampDisplay.append(Display.display(reverse(bottomLamps)));

        return lampDisplay.toString();
    }

    private void configureLampsToShow(int minutes) {
        while (minutes > 0) {

            if(multipleOf(15, minutes)) {
                minutes = configureTopRowOfLamps(minutes, RED);
                continue;
            }

            if (multipleOf(5, minutes)) {
                minutes = configureTopRowOfLamps(minutes, YELLOW);
                continue;
            }


            minutes = configureBottomRowOfLamps(minutes);
        }
    }

    private int configureBottomRowOfLamps(int hours) {
        bottomLamps.add(YELLOW);
        hours = hours - 1;
        return hours;
    }

    private int configureTopRowOfLamps(int hours, ClockStatus status) {
        topLamps.add(status);
        hours = hours - 5;
        return hours;
    }

    private boolean multipleOf(int multiple, int minutes) {
        return (minutes % multiple == 0);
    }
}

package berlinclock;

import static berlinclock.ClockStatus.OFF;
import static berlinclock.ClockStatus.YELLOW;

public class YellowLamp {

    public String display(int seconds) {
        if (even(seconds)) {
            return YELLOW.toString();
        }
        return OFF.toString();
    }

    private boolean even(int seconds) {
        return seconds % 2 == 0;
    }
}


test

package berlinclock;

import org.junit.Test;

import static org.assertj.core.api.Assertions.assertThat;

public class BerlinClockTest {
    private static final String OFF = "OFF";

    private final BerlinClock clock = new BerlinClock();

    @Test
    public void allLampsOffForNewlyCreatedClock() {
        assertThat(clock.getYellowLamp()).isEqualTo(OFF);
        assertThat(clock.displayHourLamps()).isEqualTo("top:\n\nbottom:\n");
        assertThat(clock.displayMinuteLamps()).isEqualTo("top:\n\nbottom:\n");
    }

    @Test
    public void yellowLampIsOffWhenClockHasAnOddNumberOfSeconds() {
        clock.setSeconds(1);
        assertThat(clock.getYellowLamp()).isEqualTo(OFF);
    }

    @Test
    public void yellowLampIsOnWhenClockHasAnEvenNumberOfSeconds() {
        clock.setSeconds(2);
        assertThat(clock.getYellowLamp()).isEqualTo("YELLOW");
    }

    @Test
    public void onlyLeftBottomRedLampIsOnWhenHourIsOne() {
        clock.setHours(1);
        clock.setSeconds(0);

        String hourLamps = clock.displayHourLamps();
        assertThat(hourLamps).isEqualTo("top:\n\nbottom:\nRED ");
    }

    @Test
    public void allTopRedLampsAreOnWhenHourIsTwenty() {
        clock.setHours(20);
        clock.setSeconds(0);

        String hourLamps = clock.displayHourLamps();
        assertThat(hourLamps).isEqualTo("top:\nRED RED RED RED \nbottom:\n");
    }

    @Test
    public void allBottomRedLampsAreOnWhenHourIsTwentyFour() {
        clock.setHours(24);
        clock.setSeconds(0);

        String hourLamps = clock.displayHourLamps();
        assertThat(hourLamps).isEqualTo("top:\nRED RED RED RED \nbottom:\nRED RED RED RED ");
    }

    @Test
    public void oneYellowLampShownWhenClockDisplaysFiveMinutes() {
        clock.setHours(0);
        clock.setMinutes(5);
        clock.setSeconds(0);

        String minuteLamps = clock.displayMinuteLamps();
        assertThat(minuteLamps).isEqualTo("top:\nYELLOW \nbottom:\n");
    }

    @Test
     public void redLampShownWhenClockDisplaysQuarterPastForMinutes() {
        clock.setHours(0);
        clock.setMinutes(15);
        clock.setSeconds(0);

        String minuteLamps = clock.displayMinuteLamps();
        assertThat(minuteLamps).isEqualTo("top:\nYELLOW YELLOW RED \nbottom:\n");
    }

    @Test
    public void twoRedLampsShownWhenClockDisplaysHalfPast() {
        clock.setHours(0);
        clock.setMinutes(30);
        clock.setSeconds(0);

        String minuteLamps = clock.displayMinuteLamps();
        assertThat(minuteLamps).isEqualTo("top:\nYELLOW YELLOW RED YELLOW YELLOW RED \nbottom:\n");
    }

    @Test
    public void threeRedLampsShownWhenClockDisplaysQuarterTo() {
        clock.setHours(0);
        clock.setMinutes(45);
        clock.setSeconds(0);

        String minuteLamps = clock.displayMinuteLamps();
        assertThat(minuteLamps).isEqualTo("top:\nYELLOW YELLOW RED YELLOW YELLOW RED YELLOW YELLOW RED \nbottom:\n");
    }

    @Test
    public void allLightsInTopRowForMinutesShownForFiftyFive() {
        clock.setHours(0);
        clock.setMinutes(55);
        clock.setSeconds(0);

        String minuteLamps = clock.displayMinuteLamps();
        assertThat(minuteLamps).isEqualTo("top:\nYELLOW YELLOW RED YELLOW YELLOW RED YELLOW YELLOW RED YELLOW YELLOW \nbottom:\n");
    }

    @Test
    public void allBottomLightsForMinutesShownForFiftyNine() {
        clock.setHours(0);
        clock.setMinutes(59);
        clock.setSeconds(0);

        assertThat(clock.displayMinuteLamps()).isEqualTo("top:\nYELLOW YELLOW RED YELLOW YELLOW RED YELLOW YELLOW RED YELLOW YELLOW \nbottom:\nYELLOW YELLOW YELLOW YELLOW ");
    }

    @Test
    public void fullySetClockShowsCorrectLampDisplay() {
        clock.setHours(16);
        clock.setMinutes(37);
        clock.setSeconds(16);

        assertThat(clock.getYellowLamp()).isEqualTo("YELLOW");
        assertThat(clock.displayHourLamps()).isEqualTo("top:\nRED RED RED \nbottom:\nRED ");
        assertThat(clock.displayMinuteLamps()).isEqualTo("top:\nYELLOW YELLOW RED YELLOW YELLOW RED YELLOW \nbottom:\nYELLOW YELLOW ");
    }
}
