# Physical modelisation of the context

For our probleme, we suppose a planet of mass $M$ and a satellite of mass $m$ that is orbiting around it.
Our first objective is to get the system of differential equation that define our closed system, for this we're gonna use the famous Newton's second law $\vec{F} = m\vec{a}$ that says the sum of forces equal mass time acceleration.
For our system, there is only one force that is applied on our satellite which is gravity in the direction going from the satellite to the center of gravity of the planet in a straight line.

![](image/physic_context.jpeg) 

Using the image above, we first can observe that the position of our satellite at every moment is 
$$
\begin{equation} 
\vec{p} = r \cdot \vec{v}
\end{equation}
$$

then 

$$\begin{equation} 
\vec{vel} = \frac{d\vec{p}}{dt} = \frac{dr}{dt} \cdot \vec{v} + r \cdot \frac{d\vec{v}}{dt} 
\end{equation}
$$

and 

$$ 
\begin{equation} \vec{a} = \frac{d\vec{vel}}{dt} = \frac{d^{2}r}{dt^{2}} \cdot \vec{v} + 2 \frac{dr}{dt} \cdot \frac{d\vec{v}}{dt} + r \cdot \frac{d^{2}\vec{v}}{dt^{2}} 
\end{equation} 
$$

but we also know that 

$$ 
\begin{equation}
    \begin{cases}
        \vec{u} = sin(\varphi) \vec{x} - cos(\varphi) \vec{y}\\
        \vec{v} = cos(\varphi) \vec{x} + sin(\varphi) \vec{y}\\
    \end{cases}
\end{equation}
$$
Then, considering $ \vec{x} $ and $ \vec{y} $ are constant in function of time, we have :
$$ 
\begin{equation*}
    \begin{cases}
        \frac{d\vec{u}}{dt} = \frac{d\varphi}{dt} \cdot (cos(\varphi) \vec{x} + sin(\varphi) \vec{y}) \\
        \frac{d\vec{v}}{dt} = \frac{d\varphi}{dt} \cdot (- sin(\varphi) \vec{x} + cos(\varphi) \vec{y})\\
    \end{cases}
\end{equation*}
$$

$$ 
\begin{equation}
    \begin{cases}
        \frac{d\vec{u}}{dt} = \frac{d\varphi}{dt} \cdot \vec{v} \\
        \frac{d\vec{v}}{dt} = \frac{d\varphi}{dt} \cdot (- \vec{u})\\
    \end{cases}
\end{equation}
$$

and by re deriving in function of t we obtain :

$$ 
\begin{equation}
    \begin{cases}
        \frac{d^{2}\vec{u}}{dt^{2}} = \frac{d^{2}\varphi}{dt^{2}} \cdot \vec{v} + (\frac{d\varphi}{dt})^{2} \cdot (- \vec{u}) \\
        \frac{d^{2}\vec{v}}{dt^{2}} = \frac{d^{2}\varphi}{dt^{2}} \cdot (- \vec{u}) - (\frac{d\varphi}{dt})^{2} \cdot \vec{v} \\
    \end{cases}
\end{equation}
$$

Thus our equation $(3)$ becomes :

$$ \begin{equation} 
\vec{a} = \frac{d^{2}r}{dt^{2}} \cdot \vec{v} - 2 \frac{dr}{dt} \cdot \frac{d\varphi}{dt} \cdot \vec{u} - r (\frac{d^{2}\varphi}{dt^{2}} \cdot \vec{u} + (\frac{d\varphi}{dt})^{2} \cdot \vec{v}) 
\end{equation} $$

Then using Newton's second law, we get :

$$ 
\begin{equation}
    \begin{cases}
        - \frac{M \cdot m}{r^{2}}G =  m (\frac{d^{2}r}{dt^{2}} - r (\frac{d\varphi}{dt})^{2} ) \\
        0 =  2 \frac{dr}{dt} \cdot \frac{d\varphi}{dt} \cdot \vec{u} + r \cdot \frac{d^{2}\varphi}{dt^{2}} \cdot \vec{u} \\
    \end{cases}
\end{equation}
$$
Which we can simplify by dividing by $m$ on both sides of the first equation
$$ 
\begin{equation}
    \begin{cases}
        - \frac{M}{r^{2}}G =  \frac{d^{2}r}{dt^{2}} - r(\frac{d\varphi}{dt})^{2} \\
        0 =  2 \frac{dr}{dt} \cdot \frac{d\varphi}{dt}  + r \cdot \frac{d^{2}\varphi}{dt^{2}} \\
    \end{cases}
\end{equation}
$$

Then a first thing to notice is that the second equation of our system is the derivative of $ r^{2} \frac{d\varphi}{dt} $, we thus deduce that that quantity is equal to a constant $c \in \mathbb{R}$.

Then we need to tackle the first equation of our system so as to obtain a classic second order differential equation. For this, we will first need to notice that our $r$ that was until now a function of $t$ can also be seen as a function of $\varphi$, indeed if we see the solution of this system of differential equation as an orbit, it is quite obvious we can associate to every value of $\varphi$ a unique value of $r$.
Building from this, we define the function $u$ such that $u(\varphi) = \frac{1}{r(\varphi)}$ and notice the astuce of writing $\varphi$ as a function of $t$ then we can rewrite :

$$ 
\begin{equation*}
    \begin{align*}
    \frac{dr}{dt} &= \frac{dr}{d\varphi} \frac{d\varphi}{dt} \quad [\textit{Chain rule}] \\
                &= \frac{d\frac{1}{u}}{d\varphi} \frac{d\varphi}{dt} \quad [\textit{by definition of u}] \\
                &= \frac{du}{d\varphi} (-\frac{1}{u^{2}}) \frac{d\varphi}{dt} \\
                &= -\frac{du}{d\varphi} c \quad [r^{2} \frac{d\varphi}{dt} = c] \\

    \end{align*}
\end{equation*}
$$

We can similarly rewrite $\frac{d^{2}r}{dt^{2}}$ :

$$ 
\begin{equation*}
    \begin{align*}
    \frac{d^{2}r}{dt^{2}} &= \frac{d(-\frac{du}{d\varphi} c)}{dt} \quad [\textit{see the result above on } \frac{dr}{dt}] \\
                &= -c \frac{d(\frac{du}{d\varphi})}{d\varphi} \frac{d\varphi}{dt} \quad [\textit{Chain rule and linearity of derivation}] \\
                &= -c \frac{d^{2}u}{d\varphi^{2}} \frac{d\varphi}{dt} \\
                &= -c^{2} \frac{d^{2}u}{d\varphi^{2}} u^{2} \frac{d\varphi}{dt} \quad [r^{2} \frac{d\varphi}{dt} = c] \\

    \end{align*}
\end{equation*}
$$

From this we deduce that $\frac{d^{2}r}{dt^{2}} r^{2} = -c^{2} \frac{d^{2}u}{d\varphi^{2}}$, then we can rewrite our system $(9)$ as such :

$$ 
\begin{equation}
    \begin{cases}
        - M G =  \frac{d^{2}r}{dt^{2}} r^{2} - r^{3} (\frac{d\varphi}{dt})^{2} \\
        r^{2} \frac{d\varphi}{dt} = c \\
    \end{cases}
\end{equation}
$$

$$ 
\begin{equation}
    \begin{cases}
        - M G =  -c^{2} \frac{d^{2}u}{d\varphi^{2}} - u c^{2}  \\
        r^{2} \frac{d\varphi}{dt} = c \\
    \end{cases}
\end{equation}
$$

$$ 
\begin{equation}
    \begin{cases}
         \frac{M G}{c^{2}} = \frac{d^{2}u}{d\varphi^{2}} + u  \\
        r^{2} \frac{d\varphi}{dt} = c \\
    \end{cases}
\end{equation}
$$

Our first equation has turned into a classic second order differential equation whose answer is known.